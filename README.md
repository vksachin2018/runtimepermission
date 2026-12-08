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
                <com.google.android.material.card.MaterialCardView
                    android:id="@+id/cardReadinessPill"
                    android:layout_width="wrap_content"
                    android:layout_height="wrap_content"
                    app:cardBackgroundColor="@color/obsidian_surface"
                    app:cardCornerRadius="16dp"
                    app:cardElevation="0dp"
                    app:strokeColor="@color/obsidian_card_border"
                    app:strokeWidth="1dp">

                    <TextView
                        android:id="@+id/tvReadinessSummary"
                        android:layout_width="wrap_content"
                        android:layout_height="wrap_content"
                        android:paddingHorizontal="12dp"
                        android:paddingVertical="6dp"
                        android:text="0/2 Ready"
                        android:textColor="@color/accent_cyan"
                        android:textSize="12sp"
                        android:textStyle="bold" />
                </com.google.android.material.card.MaterialCardView>
            </LinearLayout>

            <!-- Master Action Triggers -->
            <LinearLayout
                android:layout_width="match_parent"
                android:layout_height="wrap_content"
                android:layout_marginTop="20dp"
                android:orientation="horizontal">

                <com.google.android.material.button.MaterialButton
                    android:id="@+id/btnRequestAll"
                    android:layout_width="0dp"
                    android:layout_height="52dp"
                    android:layout_marginEnd="8dp"
                    android:layout_weight="1"
                    android:text="Request All"
                    android:textColor="@color/white"
                    app:backgroundTint="@color/accent_purple"
                    app:cornerRadius="12dp"
                    app:icon="@drawable/ic_shield_24"
                    app:iconTint="@color/white" />

                <com.google.android.material.button.MaterialButton
                    android:id="@+id/btnRefresh"
                    style="?attr/materialButtonOutlinedStyle"
                    android:layout_width="0dp"
                    android:layout_height="52dp"
                    android:layout_marginStart="8dp"
                    android:layout_weight="1"
                    android:text="Check Status"
                    android:textColor="@color/obsidian_text_primary"
                    app:cornerRadius="12dp"
                    app:icon="@drawable/ic_refresh_24"
                    app:iconTint="@color/obsidian_text_primary"
                    app:strokeColor="@color/obsidian_card_border" />
            </LinearLayout>

            <TextView
                android:layout_width="wrap_content"
                android:layout_height="wrap_content"
                android:layout_marginTop="24dp"
                android:layout_marginBottom="12dp"
                android:letterSpacing="0.08"
                android:text="PERMISSION CONTROLLERS"
                android:textColor="@color/obsidian_text_secondary"
                android:textSize="11sp"
                android:textStyle="bold" />

            <!-- Camera Permission Card -->
            <com.google.android.material.card.MaterialCardView
                android:id="@+id/cardCamera"
                android:layout_width="match_parent"
                android:layout_height="wrap_content"
                android:layout_marginBottom="16dp"
                app:cardBackgroundColor="@color/obsidian_card"
                app:cardCornerRadius="16dp"
                app:cardElevation="4dp"
                app:strokeColor="@color/obsidian_card_border"
                app:strokeWidth="1dp">

                <LinearLayout
                    android:layout_width="match_parent"
                    android:layout_height="wrap_content"
                    android:orientation="vertical"
                    android:padding="16dp">

                    <LinearLayout
                        android:layout_width="match_parent"
                        android:layout_height="wrap_content"
                        android:gravity="center_vertical"
                        android:orientation="horizontal">

                        <ImageView
                            android:layout_width="28dp"
                            android:layout_height="28dp"
                            android:src="@drawable/ic_camera_24"
                            app:tint="@color/accent_cyan"
                            tools:ignore="ContentDescription" />

                        <LinearLayout
                            android:layout_width="0dp"
                            android:layout_height="wrap_content"
                            android:layout_marginStart="12dp"
                            android:layout_weight="1"
                            android:orientation="vertical">

                            <TextView
                                android:layout_width="wrap_content"
                                android:layout_height="wrap_content"
                                android:text="Camera Permission"
                                android:textColor="@color/obsidian_text_primary"
                                android:textSize="15sp"
                                android:textStyle="bold" />

                            <TextView
                                android:layout_width="wrap_content"
                                android:layout_height="wrap_content"
                                android:layout_marginTop="2dp"
                                android:text="android.permission.CAMERA"
                                android:textColor="@color/obsidian_text_secondary"
                                android:textSize="11sp" />
                        </LinearLayout>

                        <!-- Status Badge -->
                        <TextView
                            android:id="@+id/tvCameraStatus"
                            android:layout_width="wrap_content"
                            android:layout_height="wrap_content"
                            android:paddingHorizontal="10dp"
                            android:paddingVertical="4dp"
                            android:text="Denied"
                            android:textColor="@color/status_denied_text"
                            android:textSize="11sp"
                            android:textStyle="bold" />
                    </LinearLayout>

                    <TextView
                        android:layout_width="match_parent"
                        android:layout_height="wrap_content"
                        android:layout_marginTop="12dp"
                        android:text="Required for capturing live camera frames, photos, and scanning hardware barcodes."
                        android:textColor="@color/obsidian_text_secondary"
                        android:textSize="13sp" />

                    <com.google.android.material.button.MaterialButton
                        android:id="@+id/btnActionCamera"
                        android:layout_width="match_parent"
                        android:layout_height="44dp"
                        android:layout_marginTop="14dp"
                        android:text="Grant Camera"
                        android:textColor="@color/white"
                        app:backgroundTint="@color/accent_blue"
                        app:cornerRadius="10dp" />
                </LinearLayout>
            </com.google.android.material.card.MaterialCardView>

            <!-- Storage Permission Card -->
            <com.google.android.material.card.MaterialCardView
                android:id="@+id/cardStorage"
                android:layout_width="match_parent"
                android:layout_height="wrap_content"
                android:layout_marginBottom="24dp"
                app:cardBackgroundColor="@color/obsidian_card"
                app:cardCornerRadius="16dp"
                app:cardElevation="4dp"
                app:strokeColor="@color/obsidian_card_border"
                app:strokeWidth="1dp">

                <LinearLayout
                    android:layout_width="match_parent"
                    android:layout_height="wrap_content"
                    android:orientation="vertical"
                    android:padding="16dp">

                    <LinearLayout
                        android:layout_width="match_parent"
                        android:layout_height="wrap_content"
                        android:gravity="center_vertical"
                        android:orientation="horizontal">

                        <ImageView
                            android:layout_width="28dp"
                            android:layout_height="28dp"
                            android:src="@drawable/ic_folder_24"
                            app:tint="@color/accent_purple"
                            tools:ignore="ContentDescription" />

                        <LinearLayout
                            android:layout_width="0dp"
                            android:layout_height="wrap_content"
                            android:layout_marginStart="12dp"
                            android:layout_weight="1"
                            android:orientation="vertical">

                            <TextView
                                android:layout_width="wrap_content"
                                android:layout_height="wrap_content"
                                android:text="Storage / Media Permission"
                                android:textColor="@color/obsidian_text_primary"
                                android:textSize="15sp"
                                android:textStyle="bold" />

                            <TextView
                                android:id="@+id/tvStoragePermissionName"
                                android:layout_width="wrap_content"
                                android:layout_height="wrap_content"
                                android:layout_marginTop="2dp"
                                android:text="READ_MEDIA_IMAGES (API 33+)"
                                android:textColor="@color/obsidian_text_secondary"
                                android:textSize="11sp" />
                        </LinearLayout>

                        <!-- Status Badge -->
                        <TextView
                            android:id="@+id/tvStorageStatus"
                            android:layout_width="wrap_content"
                            android:layout_height="wrap_content"
                            android:paddingHorizontal="10dp"
                            android:paddingVertical="4dp"
                            android:text="Denied"
                            android:textColor="@color/status_denied_text"
                            android:textSize="11sp"
                            android:textStyle="bold" />
                    </LinearLayout>

                    <TextView
                        android:layout_width="match_parent"
                        android:layout_height="wrap_content"
                        android:layout_marginTop="12dp"
                        android:text="Required for reading shared media items and accessing device gallery storage safely."
                        android:textColor="@color/obsidian_text_secondary"
                        android:textSize="13sp" />

                    <com.google.android.material.button.MaterialButton
                        android:id="@+id/btnActionStorage"
                        android:layout_width="match_parent"
                        android:layout_height="44dp"
                        android:layout_marginTop="14dp"
                        android:text="Grant Storage"
                        android:textColor="@color/white"
                        app:backgroundTint="@color/accent_purple"
                        app:cornerRadius="10dp" />
                </LinearLayout>
            </com.google.android.material.card.MaterialCardView>

            <!-- Event Log Section -->
            <LinearLayout
                android:layout_width="match_parent"
                android:layout_height="wrap_content"
                android:gravity="center_vertical"
                android:orientation="horizontal">

                <TextView
                    android:layout_width="0dp"
                    android:layout_height="wrap_content"
                    android:layout_weight="1"
                    android:letterSpacing="0.08"
                    android:text="PERMISSION ACTIVITY LOG"
                    android:textColor="@color/obsidian_text_secondary"
                    android:textSize="11sp"
                    android:textStyle="bold" />

                <com.google.android.material.button.MaterialButton
                    android:id="@+id/btnClearLog"
                    style="?attr/borderlessButtonStyle"
                    android:layout_width="wrap_content"
                    android:layout_height="36dp"
                    android:text="Clear Log"
                    android:textColor="@color/obsidian_text_secondary"
                    android:textSize="11sp" />
            </LinearLayout>

            <com.google.android.material.card.MaterialCardView
                android:layout_width="match_parent"
                android:layout_height="wrap_content"
                android:layout_marginTop="8dp"
                app:cardBackgroundColor="@color/obsidian_surface"
                app:cardCornerRadius="12dp"
                app:cardElevation="0dp"
                app:strokeColor="@color/obsidian_card_border"
                app:strokeWidth="1dp">

                <TextView
                    android:id="@+id/tvEventLog"
                    android:layout_width="match_parent"
                    android:layout_height="wrap_content"
                    android:fontFamily="monospace"
                    android:minHeight="100dp"
                    android:padding="12dp"
                    android:text="[System] Initialized Runtime Permissions Control Center.\n"
                    android:textColor="@color/obsidian_text_secondary"
                    android:textSize="11sp" />
            </com.google.android.material.card.MaterialCardView>

        </LinearLayout>
    </androidx.core.widget.NestedScrollView>

</androidx.constraintlayout.widget.ConstraintLayout>

```

## AndroidManifest.xml
```
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools">

    <uses-permission android:name="android.permission.CAMERA" />
    <uses-feature android:name="android.hardware.camera" android:required="false" />

    <uses-permission android:name="android.permission.READ_MEDIA_IMAGES" tools:ignore="SelectedPhotoAccess" />
    <uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE"
        android:maxSdkVersion="32" />

    <application
        android:allowBackup="true"
        android:dataExtractionRules="@xml/data_extraction_rules"
        android:fullBackupContent="@xml/backup_rules"
        android:icon="@mipmap/ic_launcher"
        android:label="@string/app_name"
        android:roundIcon="@mipmap/ic_launcher_round"
        android:supportsRtl="true"
        android:theme="@style/Theme.Ex6Pmd">
        <activity
            android:name=".MainActivity"
            android:exported="true"
            android:windowSoftInputMode="adjustResize">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />

                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>
    </application>

</manifest>

```


## OUTPUT
<img width="1917" height="1077" alt="Screenshot 2026-12-08 120424" src="https://github.com/user-attachments/assets/f88b40f1-a17e-40fd-8a49-f14f6ff07443" />

<img width="1912" height="1075" alt="Screenshot 2026-12-08 120613" src="https://github.com/user-attachments/assets/fc761e0e-edf3-4093-832b-00e2922a498f" />

<img width="1917" height="1078" alt="Screenshot 2026-12-08 120821" src="https://github.com/user-attachments/assets/c952fd82-c1fd-47b1-9199-7435a326c81c" />

<img width="1917" height="1075" alt="Screenshot 2026-12-08 120919" src="https://github.com/user-attachments/assets/2554446d-68c7-4c8f-ace0-4a58e6e21713" />

<img width="1917" height="1078" alt="Screenshot 2026-12-08 121012" src="https://github.com/user-attachments/assets/dc497f19-231b-41c8-aff4-4c9d75e10032" />





## RESULT
Thus a Simple Android Application to request storage and camera permission at RunTime in Android Studio is developed and executed successfully.
