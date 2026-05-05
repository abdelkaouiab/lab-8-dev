# 📱 Lab 8 — Threads & AsyncTask (Android Java)

## 🎯 Objectif

Ce TP a pour objectif de comprendre comment exécuter des traitements longs en Android sans bloquer l’interface utilisateur.

On apprend à :

* Utiliser le **UI Thread** et le **Worker Thread**
* Créer un **Thread avec Runnable**
* Mettre à jour l’interface avec **Handler**
* Utiliser **AsyncTask** pour les tâches longues avec progression

---

## 🧠 Concepts importants

### 1) UI Thread (Main Thread)

C’est le thread principal qui :

* Affiche l’interface (TextView, Button…)
* Gère les clics
* Exécute `onCreate()`

⚠️ Si on fait un traitement long ici → application bloquée (ANR)

### 2) Worker Thread

Thread utilisé pour :

* Calculs lourds
* Chargement d’images
* Réseau

➡️ Il fonctionne en arrière-plan

### 3) Problème

Un thread de fond ne peut PAS modifier directement l’interface.

❌ Erreur : `CalledFromWrongThreadException`

### 4) Solution

Revenir au UI Thread avec :

* `Handler.post()`
* `runOnUiThread()`
* `view.post()`

### 5) AsyncTask (pédagogique)

Permet de simplifier :

* `onPreExecute()` → avant
* `doInBackground()` → traitement
* `onProgressUpdate()` → progression
* `onPostExecute()` → résultat

---

## 🏗️ Structure de l’application

L’application contient :

* TextView (statut)
* ProgressBar
* ImageView
* 3 boutons :

  * Charger image (Thread)
  * Calcul lourd (AsyncTask)
  * Afficher Toast

---

## 🧩 Interface XML

```xml
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    android:padding="16dp">

    <TextView
        android:id="@+id/txtStatus"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="Statut : prêt"
        android:textSize="16sp"
        android:paddingBottom="12dp"/>

    <ProgressBar
        android:id="@+id/progressBar"
        style="?android:attr/progressBarStyleHorizontal"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:max="100"
        android:progress="0"
        android:visibility="invisible"/>

    <ImageView
        android:id="@+id/img"
        android:layout_width="120dp"
        android:layout_height="120dp"
        android:layout_marginTop="16dp"
        android:src="@mipmap/ic_launcher"/>

    <Button
        android:id="@+id/btnLoadThread"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="Charger image (Thread)"/>

    <Button
        android:id="@+id/btnCalcAsync"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="Calcul lourd (AsyncTask)"/>

    <Button
        android:id="@+id/btnToast"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="Afficher Toast"/>

</LinearLayout>
```

---

## 💻 Code Java (MainActivity)

```java
package com.example.labthreadsasynctask;

import android.graphics.Bitmap;
import android.graphics.BitmapFactory;
import android.os.AsyncTask;
import android.os.Bundle;
import android.os.Handler;
import android.os.Looper;
import android.view.View;
import android.widget.Button;
import android.widget.ImageView;
import android.widget.ProgressBar;
import android.widget.TextView;
import android.widget.Toast;

import androidx.appcompat.app.AppCompatActivity;

public class MainActivity extends AppCompatActivity {

    private TextView txtStatus;
    private ProgressBar progressBar;
    private ImageView img;
    private Handler mainHandler;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        txtStatus = findViewById(R.id.txtStatus);
        progressBar = findViewById(R.id.progressBar);
        img = findViewById(R.id.img);

        Button btnLoadThread = findViewById(R.id.btnLoadThread);
        Button btnCalcAsync = findViewById(R.id.btnCalcAsync);
        Button btnToast = findViewById(R.id.btnToast);

        mainHandler = new Handler(Looper.getMainLooper());

        btnToast.setOnClickListener(v ->
                Toast.makeText(getApplicationContext(), "UI réactive", Toast.LENGTH_SHORT).show()
        );

        btnLoadThread.setOnClickListener(v -> loadImageWithThread());

        btnCalcAsync.setOnClickListener(v -> new HeavyCalcTask().execute());
    }

    private void loadImageWithThread() {

        progressBar.setVisibility(View.VISIBLE);
        progressBar.setProgress(0);
        txtStatus.setText("Statut : chargement...");

        new Thread(() -> {

            try {
                Thread.sleep(1000);
            } catch (InterruptedException e) {
                e.printStackTrace();
            }

            Bitmap bitmap = BitmapFactory.decodeResource(getResources(), R.mipmap.ic_launcher);

            mainHandler.post(() -> {
                img.setImageBitmap(bitmap);
                progressBar.setVisibility(View.INVISIBLE);
                txtStatus.setText("Image chargée");
            });

        }).start();
    }

    private class HeavyCalcTask extends AsyncTask<Void, Integer, Long> {

        @Override
        protected void onPreExecute() {
            progressBar.setVisibility(View.VISIBLE);
            progressBar.setProgress(0);
            txtStatus.setText("Calcul...");
        }

        @Override
        protected Long doInBackground(Void... voids) {
            long result = 0;

            for (int i = 1; i <= 100; i++) {
                for (int k = 0; k < 200000; k++) {
                    result += (i * k) % 7;
                }
                publishProgress(i);
            }

            return result;
        }

        @Override
        protected void onProgressUpdate(Integer... values) {
            progressBar.setProgress(values[0]);
        }

        @Override
        protected void onPostExecute(Long result) {
            progressBar.setVisibility(View.INVISIBLE);
            txtStatus.setText("Résultat = " + result);
        }
    }
}
```

---

## ✅ Résultat attendu

* Le bouton **Toast** fonctionne instantanément
* Le bouton **Thread** charge l’image sans bloquer l’UI
* Le bouton **AsyncTask** affiche une progression fluide

➡️ L’interface reste toujours réactive ✔️

---

## 🧾 Conclusion

Ce TP montre comment éviter de bloquer l’interface en Android.

À retenir :

* Ne jamais faire de traitement long dans le UI Thread
* Utiliser un Thread ou AsyncTask
* Toujours revenir au UI Thread pour modifier l’interface

---

## 🧠 Résumé rapide

* UI Thread = interface
* Worker Thread = traitement
* Handler = retour vers UI
* AsyncTask = simplification pédagogique
