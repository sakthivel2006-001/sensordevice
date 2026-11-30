# Ex.No:4 Develop a simple application to display the avaliable sensor in android mobile devices using Sensor Manager in android studio.
## NAME: ANNIE ANJANA A
## REGISTER NUMBER: 212224040025
## AIM:

To develop a sensor application to use the sensor manager class to identify and get the list of available sensors on a device. in Android Studio.

## EQUIPMENTS REQUIRED:

Android Studio(Min.required Giraffe)

## ALGORITHM:

Step 1: Open Android Stdio and then click on File -> New -> New project.

Step 2: Then type the Application name as Sensor and click Next. 

Step 3: Then select the Minimum SDK as shown below and click Next.

Step 4: Then select the Empty Activity and click Next. Finally click Finish.

Step 5: Design layout in activity_main.xml.

Step 6: Display avaliable sensor in android mobile devices.

Step 7: Save and run the application.

## PROGRAM:
```
/*
Program to print the avaliable sensor in android mobile devices”.
Developed by: SAKTHIVEL S
Registeration Number : 212223220090
*/
```
## XML Code
```
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    android:padding="16dp">

    <TextView
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="@string/app_title"
        android:textSize="22sp"
        android:textStyle="bold"
        android:layout_marginBottom="15dp"/>

    <TextView
        android:id="@+id/txtSensorStatus"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="@string/checking_proximity_sensor"
        android:textSize="18sp"
        android:padding="8dp"/>

    <TextView
        android:id="@+id/txtDistance"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="@string/initial_distance"
        android:textSize="18sp"
        android:padding="8dp"/>

    <TextView
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="@string/available_sensors"
        android:textSize="20sp"
        android:textStyle="bold"
        android:layout_marginTop="15dp"
        android:layout_marginBottom="10dp"/>

    <ListView
        android:id="@+id/listViewSensors"
        android:layout_width="match_parent"
        android:layout_height="0dp"
        android:layout_weight="1"/>

</LinearLayout>

```
## Java Code
```
package com.example.proximitysensor;

import android.hardware.Sensor;
import android.hardware.SensorEvent;
import android.hardware.SensorEventListener;
import android.hardware.SensorManager;
import android.os.Bundle;
import android.widget.ArrayAdapter;
import android.widget.ListView;
import android.widget.TextView;

import androidx.appcompat.app.AppCompatActivity;

import java.util.ArrayList;
import java.util.List;

public class MainActivity extends AppCompatActivity
        implements SensorEventListener {

    private SensorManager sensorManager;
    private Sensor proximitySensor;

    private TextView txtSensorStatus;
    private TextView txtDistance;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        txtSensorStatus = findViewById(R.id.txtSensorStatus);
        txtDistance = findViewById(R.id.txtDistance);
        ListView listViewSensors = findViewById(R.id.listViewSensors);

        sensorManager = (SensorManager)
                getSystemService(SENSOR_SERVICE);

        if (sensorManager != null) {
            // Get all available sensors
            List<Sensor> sensorList =
                    sensorManager.getSensorList(Sensor.TYPE_ALL);

            ArrayList<String> sensorNames = new ArrayList<>();

            for (Sensor sensor : sensorList) {
                sensorNames.add(getString(R.string.sensor_item_format,
                        sensor.getName(), sensor.getStringType()));
            }

            ArrayAdapter<String> adapter = new ArrayAdapter<>(
                    this,
                    android.R.layout.simple_list_item_1,
                    sensorNames
            );

            listViewSensors.setAdapter(adapter);

            // Get proximity sensor
            proximitySensor = sensorManager.getDefaultSensor(
                    Sensor.TYPE_PROXIMITY);

            if (proximitySensor != null) {
                txtSensorStatus.setText(R.string.proximity_sensor_available);

                sensorManager.registerListener(
                        this,
                        proximitySensor,
                        SensorManager.SENSOR_DELAY_NORMAL
                );
            } else {
                txtSensorStatus.setText(R.string.proximity_sensor_not_available);
                txtDistance.setText(R.string.distance_not_supported);
            }
        }
    }

    @Override
    public void onSensorChanged(SensorEvent event) {
        float distance = event.values[0];

        txtDistance.setText(getString(R.string.distance_format, distance));

        if (proximitySensor != null && distance < proximitySensor.getMaximumRange()) {
            txtSensorStatus.setText(R.string.object_near);
        } else {
            txtSensorStatus.setText(R.string.object_far);
        }
    }

    @Override
    public void onAccuracyChanged(Sensor sensor, int accuracy) {
    }

    @Override
    protected void onPause() {
        super.onPause();
        if (sensorManager != null) {
            sensorManager.unregisterListener(this);
        }
    }

    @Override
    protected void onResume() {
        super.onResume();

        if (proximitySensor != null && sensorManager != null) {
            sensorManager.registerListener(
                    this,
                    proximitySensor,
                    SensorManager.SENSOR_DELAY_NORMAL
            );
        }
    }
}


```
## OUTPUT
<img width="1907" height="1078" alt="Screenshot 2026-11-30 141910" src="https://github.com/user-attachments/assets/7feb4e94-dcf1-45ea-b857-928ed0a8d07f" />



## RESULT
Thus a Simple Android Application to display the avaliable sensor in android mobile devices using Sensor Manager in Android Studio is developed and executed successfully.
