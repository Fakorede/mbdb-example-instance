
## Example: WordPress-Android PR #19708

The issue is a production crash, `ClassNotFoundException: androidx.camera.core.CameraX$LensFacing`, caused by a CameraX version conflict between the app's dependency and MLKit. The fix removes the problematic scanner integration and falls back to `GmsBarcodeScanning`.

### Test patch, with surrounding context showing the affected class and methods

```diff
diff --git a/WordPress/src/test/java/org/wordpress/android/ui/qrcodeauth/QRCodeAuthViewModelTest.kt b/WordPress/src/test/java/org/wordpress/android/ui/qrcodeauth/QRCodeAuthViewModelTest.kt
--- a/WordPress/src/test/java/org/wordpress/android/ui/qrcodeauth/QRCodeAuthViewModelTest.kt
+++ b/WordPress/src/test/java/org/wordpress/android/ui/qrcodeauth/QRCodeAuthViewModelTest.kt
@@ -84,8 +80,6 @@ class QRCodeAuthViewModelTest : BaseUnitTest() {
     @Mock
     lateinit var analyticsTrackerWrapper: AnalyticsTrackerWrapper
 
-    @Mock
-    lateinit var barcodeScanningTracker: BarcodeScanningTracker
     private val uiStateMapper = QRCodeAuthUiStateMapper()
 
     private val validQueryParams = mapOf(DATA_KEY to DATA, TOKEN_KEY to TOKEN)
@@ -95,8 +89,6 @@ class QRCodeAuthViewModelTest : BaseUnitTest() {
     private val errorTrackingMapAuthFailed = mutableMapOf("error" to "authentication_failed", "origin" to "menu")
     private val errorTrackingMapExpiredToken = mutableMapOf("error" to "expired_token", "origin" to "menu")
 
-    private val failureStatus = CodeScannerStatus.Failure("Failure", CodeScanningErrorType.Unknown)
-
     @Before
     fun setUp() {
         viewModel = QRCodeAuthViewModel(
@@ -104,8 +96,7 @@ class QRCodeAuthViewModelTest : BaseUnitTest() {
             uiStateMapper,
             networkUtilsWrapper,
             validator,
-            analyticsTrackerWrapper,
-            barcodeScanningTracker
+            analyticsTrackerWrapper
         )
 
         whenever(networkUtilsWrapper.isNetworkAvailable()).thenReturn(true)
@@ -520,22 +510,12 @@ class QRCodeAuthViewModelTest : BaseUnitTest() {
     fun `when scan fails, then finish activity event is raised`() {
         val actionEvents = mutableListOf<QRCodeAuthActionEvent>()
         testWithData(actionEvents = actionEvents) {
-            viewModel.onScanFailure(failureStatus)
+            viewModel.onScanFailure()
 
             assertThat(actionEvents.last()).isInstanceOf(QRCodeAuthActionEvent.FinishActivity::class.java)
         }
     }
 
-    @Test
-    fun `when scan fails, then scan failed is tracked`() {
-        val actionEvents = mutableListOf<QRCodeAuthActionEvent>()
-        testWithData(actionEvents = actionEvents) {
-            viewModel.onScanFailure(failureStatus)
-
-            verify(barcodeScanningTracker).trackScanFailure(ScanningSource.QRCODE_LOGIN, failureStatus.type)
-        }
-    }
-
     @Test
     fun `given valid scan, when no network connection, then no internet error is shown`() {
```

`setUp()` is used by all 36 tests in this class. The base commit's constructor still requires `barcodeScanningTracker` as a 6th, non-defaulted argument, so `setUp()` fails to compile against a 5-argument call, and no test in the file can be collected.

An unrelated, fully untouched test, shown below at base commit, does not reference `barcodeScanningTracker`, `CodeScannerStatus`, or `onScanFailure` anywhere in its own body:

```kotlin
@Test
fun `given valid qr code, when scanned qrcode, then validated is shown`() {
    val uiStates = mutableListOf<QRCodeAuthUiState>()
    testWithData(uiStates) {
        initValidate()
        viewModel.start()
        viewModel.onScanSuccess(SCANNED_VALUE)
        assertThat(uiStates.last().type).isEqualTo(VALIDATED)
    }
}
```

### Fix patch, with surrounding context

```diff
diff --git a/WordPress/src/main/java/org/wordpress/android/ui/qrcodeauth/QRCodeAuthViewModel.kt b/WordPress/src/main/java/org/wordpress/android/ui/qrcodeauth/QRCodeAuthViewModel.kt
--- a/WordPress/src/main/java/org/wordpress/android/ui/qrcodeauth/QRCodeAuthViewModel.kt
+++ b/WordPress/src/main/java/org/wordpress/android/ui/qrcodeauth/QRCodeAuthViewModel.kt
@@ -55,15 +52,12 @@ class QRCodeAuthViewModel @Inject constructor(
     private val uiStateMapper: QRCodeAuthUiStateMapper,
     private val networkUtilsWrapper: NetworkUtilsWrapper,
     private val validator: QRCodeAuthValidator,
-    private val analyticsTrackerWrapper: AnalyticsTrackerWrapper,
-    private val barcodeScanningTracker: BarcodeScanningTracker
+    private val analyticsTrackerWrapper: AnalyticsTrackerWrapper
 ) : ViewModel() {
     ...
     fun onScanSuccess(scannedValue: String?) {
-        barcodeScanningTracker.trackSuccess(ScanningSource.QRCODE_LOGIN)
         track(Stat.QRLOGIN_SCANNER_SCANNED_CODE)
         process(scannedValue)
     }
 
-    fun onScanFailure(status: CodeScannerStatus.Failure) {
-        barcodeScanningTracker.trackScanFailure(ScanningSource.QRCODE_LOGIN, status.type)
-        postActionEvent(FinishActivity)
-    }
+    fun onScanFailure() {
+        track(Stat.QRLOGIN_SCANNER_DISMISSED)
+        postActionEvent(FinishActivity)
+    }
```

### Test outcomes

| Test | base_commit (`run`) | base_commit + test_patch (`test`) | base_commit + test_patch + fix_patch (`fix`) |
|---|---|---|---|
| `given valid qr code, when scanned qrcode, then validated is shown` | PASS | NONE | PASS |
| `given non empty instance state, when vm started, then state is restored` | PASS | NONE | PASS |
| *(34 more, identical shape)* | PASS | NONE | PASS |

- **test_patch_result:** 0 passed, 0 failed, 0 skipped, since the class cannot load.
- **fix_patch_result:** 36 passed. 35 of the 36 tests are untouched by the test patch.