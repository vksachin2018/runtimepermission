# Ex.No:6 Create a simple application to request storage and camera permission at RunTime using android studio.


## AIM:

To develop a simple application for RunTime Permission in Android Studio.

## EQUIPMENTS REQUIRED:

Android Studio(Min.required Giraffe)

## ALGORITHM:

Step 1: Open Android Stdio and then click on File -> New -> New project.

Step 2: Then type the Application name as runtimepermission and click Next. 

Step 3: Then select the Minimum SDK as shown below and click Next.

Step 4: Then select the Empty Activity and click Next. Finally click Finish.

Step 5: Design layout in activity_main.xml.

Step 6: Display process of runtimepermission in android mobile devices.

Step 7: Save and run the application.

## PROGRAM:
```
/*
Program to print the process of runtimepermission in android mobile devices”.
Developed by: GOKUL SACHIN K
Registeration Number : 212223220025
*/
```
## MainActivity.java
```
package com.example.ex_6pmd;

import android.Manifest;
import android.content.Intent;
import android.content.SharedPreferences;
import android.content.pm.PackageManager;
import android.net.Uri;
import android.os.Build;
import android.os.Bundle;
import android.provider.Settings;
import android.view.View;
import android.widget.Toast;

import androidx.activity.result.ActivityResultLauncher;
import androidx.activity.result.contract.ActivityResultContracts;
import androidx.annotation.NonNull;
import androidx.appcompat.app.AppCompatActivity;
import androidx.core.app.ActivityCompat;
import androidx.core.content.ContextCompat;
import androidx.core.graphics.Insets;
import androidx.core.view.ViewCompat;
import androidx.core.view.WindowCompat;
import androidx.core.view.WindowInsetsCompat;
import androidx.transition.TransitionManager;

import com.example.ex_6pmd.databinding.ActivityMainBinding;
import com.google.android.material.snackbar.Snackbar;

import java.text.SimpleDateFormat;
import java.util.Date;
import java.util.Locale;
import java.util.Map;

public class MainActivity extends AppCompatActivity {

    private ActivityMainBinding binding;

    private static final String PREF_NAME = "ex6_permissions_prefs";
    private static final String KEY_CAMERA_REQUESTED = "camera_requested";
    private static final String KEY_STORAGE_REQUESTED = "storage_requested";

    private ActivityResultLauncher<String> cameraPermissionLauncher;
    private ActivityResultLauncher<String> storagePermissionLauncher;
    private ActivityResultLauncher<String[]> multiplePermissionsLauncher;

    private final SimpleDateFormat timeFormat = new SimpleDateFormat("HH:mm:ss", Locale.getDefault());

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        WindowCompat.enableEdgeToEdge(getWindow());

        binding = ActivityMainBinding.inflate(getLayoutInflater());
        setContentView(binding.getRoot());

        ViewCompat.setOnApplyWindowInsetsListener(binding.main, (v, insets) -> {
            Insets systemBars = insets.getInsets(WindowInsetsCompat.Type.systemBars());
            v.setPadding(systemBars.left, systemBars.top, systemBars.right, systemBars.bottom);
            return insets;
        });

        setupPermissionLaunchers();
        setupUIListeners();
        updateStoragePermissionLabel();
    }

    @Override
    protected void onResume() {
        super.onResume();
        checkPermissionsAndRefreshUI();
    }

    private String getStoragePermission() {
        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.TIRAMISU) {
            return Manifest.permission.READ_MEDIA_IMAGES;
        } else {
            return Manifest.permission.READ_EXTERNAL_STORAGE;
        }
    }

    private void updateStoragePermissionLabel() {
        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.TIRAMISU) {
            binding.tvStoragePermissionName.setText("android.permission.READ_MEDIA_IMAGES (API 33+)");
        } else {
            binding.tvStoragePermissionName.setText("android.permission.READ_EXTERNAL_STORAGE (API < 33)");
        }
    }

    private void setupPermissionLaunchers() {
        cameraPermissionLauncher = registerForActivityResult(
                new ActivityResultContracts.RequestPermission(),
                isGranted -> {
                    setRequestedFlag(KEY_CAMERA_REQUESTED, true);
                    if (isGranted) {
                        logEvent("CAMERA: GRANTED");
                        showSnackbar("Camera permission granted successfully!");
                    } else {
                        boolean showRationale = ActivityCompat.shouldShowRequestPermissionRationale(this, Manifest.permission.CAMERA);
                        if (!showRationale) {
                            logEvent("CAMERA: PERMANENTLY DENIED");
                            showSnackbar("Camera permission permanently denied. Enable in Settings.");
                        } else {
                            logEvent("CAMERA: DENIED");
                            showSnackbar("Camera permission denied.");
                        }
                    }
                    checkPermissionsAndRefreshUI();
                }
        );

        storagePermissionLauncher = registerForActivityResult(
                new ActivityResultContracts.RequestPermission(),
                isGranted -> {
                    setRequestedFlag(KEY_STORAGE_REQUESTED, true);
                    String storagePerm = getStoragePermission();
                    if (isGranted) {
                        logEvent("STORAGE: GRANTED");
                        showSnackbar("Storage permission granted successfully!");
                    } else {
                        boolean showRationale = ActivityCompat.shouldShowRequestPermissionRationale(this, storagePerm);
                        if (!showRationale) {
                            logEvent("STORAGE: PERMANENTLY DENIED");
                            showSnackbar("Storage permission permanently denied. Enable in Settings.");
                        } else {
                            logEvent("STORAGE: DENIED");
                            showSnackbar("Storage permission denied.");
                        }
                    }
                    checkPermissionsAndRefreshUI();
                }
        );

        multiplePermissionsLauncher = registerForActivityResult(
                new ActivityResultContracts.RequestMultiplePermissions(),
                result -> {
                    setRequestedFlag(KEY_CAMERA_REQUESTED, true);
                    setRequestedFlag(KEY_STORAGE_REQUESTED, true);

                    boolean cameraGranted = Boolean.TRUE.equals(result.get(Manifest.permission.CAMERA));
                    String storagePerm = getStoragePermission();
                    boolean storageGranted = Boolean.TRUE.equals(result.get(storagePerm));

                    logEvent("MULTI-REQUEST -> Camera: " + (cameraGranted ? "GRANTED" : "DENIED") +
                            ", Storage: " + (storageGranted ? "GRANTED" : "DENIED"));

                    if (cameraGranted && storageGranted) {
                        showSnackbar("All requested permissions granted!");
                    } else {
                        showSnackbar("Some permissions were denied or restricted.");
                    }
                    checkPermissionsAndRefreshUI();
                }
        );
    }

    private void setupUIListeners() {
        binding.btnRequestAll.setOnClickListener(v -> {
            logEvent("Action: Request All Permissions triggered");
            String storagePerm = getStoragePermission();
            multiplePermissionsLauncher.launch(new String[]{
                    Manifest.permission.CAMERA,
                    storagePerm
            });
        });

        binding.btnRefresh.setOnClickListener(v -> {
            logEvent("Action: Status Check / Refresh");
            checkPermissionsAndRefreshUI();
            showSnackbar("Permission status refreshed.");
        });

        binding.btnActionCamera.setOnClickListener(v -> {
            boolean isGranted = ContextCompat.checkSelfPermission(this, Manifest.permission.CAMERA) == PackageManager.PERMISSION_GRANTED;
            if (isGranted) {
                showSnackbar("Camera permission is already active.");
                return;
            }

            boolean showRationale = ActivityCompat.shouldShowRequestPermissionRationale(this, Manifest.permission.CAMERA);
            boolean requestedBefore = getRequestedFlag(KEY_CAMERA_REQUESTED);

            if (!showRationale && requestedBefore) {
                logEvent("Action: Opening App Settings for Camera");
                openAppSettings();
            } else {
                if (showRationale) {
                    logEvent("Action: Showing Camera Rationale dialog");
                    showRationaleDialog("Camera Permission Required",
                            "This app requires camera access to capture live photos and scan barcodes inside the secure control center.",
                            () -> cameraPermissionLauncher.launch(Manifest.permission.CAMERA));
                } else {
                    logEvent("Action: Requesting Camera Permission");
                    cameraPermissionLauncher.launch(Manifest.permission.CAMERA);
                }
            }
        });

        binding.btnActionStorage.setOnClickListener(v -> {
            String storagePerm = getStoragePermission();
            boolean isGranted = ContextCompat.checkSelfPermission(this, storagePerm) == PackageManager.PERMISSION_GRANTED;
            if (isGranted) {
                showSnackbar("Storage permission is already active.");
                return;
            }

            boolean showRationale = ActivityCompat.shouldShowRequestPermissionRationale(this, storagePerm);
            boolean requestedBefore = getRequestedFlag(KEY_STORAGE_REQUESTED);

            if (!showRationale && requestedBefore) {
                logEvent("Action: Opening App Settings for Storage");
                openAppSettings();
            } else {
                if (showRationale) {
                    logEvent("Action: Showing Storage Rationale dialog");
                    showRationaleDialog("Storage Permission Required",
                            "This app requires storage/media access to view and manage shared images securely.",
                            () -> storagePermissionLauncher.launch(storagePerm));
                } else {
                    logEvent("Action: Requesting Storage Permission");
                    storagePermissionLauncher.launch(storagePerm);
                }
            }
        });

        binding.btnClearLog.setOnClickListener(v -> {
            binding.tvEventLog.setText("[System] Event log cleared.\n");
            showSnackbar("Log cleared.");
        });
    }

    private void checkPermissionsAndRefreshUI() {
        TransitionManager.beginDelayedTransition(binding.main);

        boolean cameraGranted = ContextCompat.checkSelfPermission(this, Manifest.permission.CAMERA) == PackageManager.PERMISSION_GRANTED;
        String storagePerm = getStoragePermission();
        boolean storageGranted = ContextCompat.checkSelfPermission(this, storagePerm) == PackageManager.PERMISSION_GRANTED;

        // Camera status badge & button update
        if (cameraGranted) {
            binding.tvCameraStatus.setText("Granted");
            binding.tvCameraStatus.setTextColor(ContextCompat.getColor(this, R.color.status_granted_text));
            binding.tvCameraStatus.setBackgroundColor(ContextCompat.getColor(this, R.color.status_granted_bg));
            binding.btnActionCamera.setText("Permission Granted");
            binding.btnActionCamera.setEnabled(false);
            binding.btnActionCamera.setBackgroundColor(ContextCompat.getColor(this, R.color.obsidian_surface));
        } else {
            boolean showRationale = ActivityCompat.shouldShowRequestPermissionRationale(this, Manifest.permission.CAMERA);
            boolean requestedBefore = getRequestedFlag(KEY_CAMERA_REQUESTED);

            if (!showRationale && requestedBefore) {
                binding.tvCameraStatus.setText("Action Needed");
                binding.tvCameraStatus.setTextColor(ContextCompat.getColor(this, R.color.status_action_text));
                binding.tvCameraStatus.setBackgroundColor(ContextCompat.getColor(this, R.color.status_action_bg));
                binding.btnActionCamera.setText("Open App Settings");
                binding.btnActionCamera.setEnabled(true);
                binding.btnActionCamera.setBackgroundColor(ContextCompat.getColor(this, R.color.accent_blue));
            } else {
                binding.tvCameraStatus.setText("Denied");
                binding.tvCameraStatus.setTextColor(ContextCompat.getColor(this, R.color.status_denied_text));
                binding.tvCameraStatus.setBackgroundColor(ContextCompat.getColor(this, R.color.status_denied_bg));
                binding.btnActionCamera.setText("Grant Camera");
                binding.btnActionCamera.setEnabled(true);
                binding.btnActionCamera.setBackgroundColor(ContextCompat.getColor(this, R.color.accent_blue));
            }
        }

        // Storage status badge & button update
        if (storageGranted) {
            binding.tvStorageStatus.setText("Granted");
            binding.tvStorageStatus.setTextColor(ContextCompat.getColor(this, R.color.status_granted_text));
            binding.tvStorageStatus.setBackgroundColor(ContextCompat.getColor(this, R.color.status_granted_bg));
            binding.btnActionStorage.setText("Permission Granted");
            binding.btnActionStorage.setEnabled(false);
            binding.btnActionStorage.setBackgroundColor(ContextCompat.getColor(this, R.color.obsidian_surface));
        } else {
            boolean showRationale = ActivityCompat.shouldShowRequestPermissionRationale(this, storagePerm);
            boolean requestedBefore = getRequestedFlag(KEY_STORAGE_REQUESTED);

            if (!showRationale && requestedBefore) {
                binding.tvStorageStatus.setText("Action Needed");
                binding.tvStorageStatus.setTextColor(ContextCompat.getColor(this, R.color.status_action_text));
                binding.tvStorageStatus.setBackgroundColor(ContextCompat.getColor(this, R.color.status_action_bg));
                binding.btnActionStorage.setText("Open App Settings");
                binding.btnActionStorage.setEnabled(true);
                binding.btnActionStorage.setBackgroundColor(ContextCompat.getColor(this, R.color.accent_purple));
            } else {
                binding.tvStorageStatus.setText("Denied");
                binding.tvStorageStatus.setTextColor(ContextCompat.getColor(this, R.color.status_denied_text));
                binding.tvStorageStatus.setBackgroundColor(ContextCompat.getColor(this, R.color.status_denied_bg));
                binding.btnActionStorage.setText("Grant Storage");
                binding.btnActionStorage.setEnabled(true);
                binding.btnActionStorage.setBackgroundColor(ContextCompat.getColor(this, R.color.accent_purple));
            }
        }

        // Readiness Pill Update
        int readyCount = (cameraGranted ? 1 : 0) + (storageGranted ? 1 : 0);
        binding.tvReadinessSummary.setText(readyCount + "/2 Ready");

        // Pulse scale animation on readiness pill
        binding.cardReadinessPill.animate().scaleX(1.1f).scaleY(1.1f).setDuration(150).withEndAction(() ->
                binding.cardReadinessPill.animate().scaleX(1.0f).scaleY(1.0f).setDuration(150).start()
        ).start();
    }

    private void openAppSettings() {
        Intent intent = new Intent(Settings.ACTION_APPLICATION_DETAILS_SETTINGS);
        Uri uri = Uri.fromParts("package", getPackageName(), null);
        intent.setData(uri);
        startActivity(intent);
    }

    private void showRationaleDialog(String title, String message, Runnable onPositive) {
        new android.app.AlertDialog.Builder(this)
                .setTitle(title)
                .setMessage(message)
                .setPositiveButton("Continue", (dialog, which) -> onPositive.run())
                .setNegativeButton("Cancel", (dialog, which) -> dialog.dismiss())
                .show();
    }

    private void logEvent(String message) {
        String timestamp = timeFormat.format(new Date());
        String logEntry = "[" + timestamp + "] " + message + "\n";
        binding.tvEventLog.append(logEntry);
    }

    private void showSnackbar(String message) {
        Snackbar.make(binding.getRoot(), message, Snackbar.LENGTH_SHORT).show();
    }

    private boolean getRequestedFlag(String key) {
        SharedPreferences prefs = getSharedPreferences(PREF_NAME, MODE_PRIVATE);
        return prefs.getBoolean(key, false);
    }

    private void setRequestedFlag(String key, boolean value) {
        SharedPreferences prefs = getSharedPreferences(PREF_NAME, MODE_PRIVATE);
        prefs.edit().putBoolean(key, value).apply();
    }
}

```


## activity_main.xml
```
<?xml version="1.0" encoding="utf-8"?>
<androidx.constraintlayout.widget.ConstraintLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:id="@+id/main"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:background="@color/obsidian_bg"
    tools:context=".MainActivity"
    tools:ignore="HardcodedText">

    <androidx.core.widget.NestedScrollView
        android:id="@+id/nestedScrollView"
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        android:clipToPadding="false"
        android:fillViewport="true"
        android:paddingBottom="24dp">

        <LinearLayout
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:orientation="vertical"
            android:padding="20dp">

            <!-- Top Header Bar -->
            <LinearLayout
                android:layout_width="match_parent"
                android:layout_height="wrap_content"
                android:gravity="center_vertical"
                android:orientation="horizontal">

                <ImageView
                    android:layout_width="36dp"
                    android:layout_height="36dp"
                    android:src="@drawable/ic_shield_24"
                    app:tint="@color/accent_purple"
                    tools:ignore="ContentDescription" />

                <LinearLayout
                    android:layout_width="0dp"
                    android:layout_height="wrap_content"
                    android:layout_marginStart="14dp"
                    android:layout_weight="1"
                    android:orientation="vertical">

                    <TextView
                        android:id="@+id/tvHeaderTitle"
                        android:layout_width="wrap_content"
                        android:layout_height="wrap_content"
                        android:text="Ex.No:6: Runtime Permissions"
                        android:textColor="@color/obsidian_text_primary"
                        android:textSize="18sp"
                        android:textStyle="bold" />

                    <TextView
                        android:id="@+id/tvHeaderSubtitle"
                        android:layout_width="wrap_content"
                        android:layout_height="wrap_content"
                        android:layout_marginTop="2dp"
                        android:text="Target SDK 37 • Samsung Galaxy A35"
                        android:textColor="@color/obsidian_text_secondary"
                        android:textSize="12sp" />
                </LinearLayout>

                <!-- Readiness Pill Card -->
                <com.google.android.material.card.Mate
