# lab-8
# LAB 8 — Threads, AsyncTask et Handler

**Cours : Programmation Mobile — Android avec Java**

---

## 1. Aperçu

Ce travail pratique apprend à exécuter un traitement long (ex. calcul lourd, chargement d'image) **sans bloquer l'interface**. Le lab construit une application Android avec des boutons : un bouton lance un traitement long, un autre affiche un Toast immédiatement. Si l'UI reste fluide, la programmation asynchrone est correcte.

---

## 2. Vue d'ensemble

### Architecture du lab

```
MainActivity
├── Bouton "Lancer traitement"  →  Worker Thread (calcul / sleep)
│       └── Handler / View.post() → mise à jour ProgressBar + TextView
├── Bouton "Test UI"            →  UI Thread → Toast immédiat
└── ImageView                   →  affichée en fin de tâche
```

### Principe fondamental

```
┌─────────────────────────────────────────┐
│              UI THREAD                  │
│  - Dessine les vues                     │
│  - Répond aux clics                     │
│  - NE doit PAS être bloqué              │
└────────────────┬────────────────────────┘
                 │  View.post() / Handler.post()
┌────────────────▼────────────────────────┐
│           WORKER THREAD                 │
│  - Thread.sleep() / calcul lourd        │
│  - I/O réseau / accès BDD               │
│  - NE peut PAS toucher les vues         │
└─────────────────────────────────────────┘
```

---

## 3. Objectifs

- Comprendre **UI Thread** et **Worker Thread**
- Créer un **Thread** avec `Runnable`
- Mettre à jour l'interface avec `View.post(...)` et **Handler**
- Utiliser une **AsyncTask** (approche pédagogique) avec progression
- Éviter les erreurs classiques (UI bloquée, mise à jour UI hors thread principal)

---

## 4. Concepts

### 4.1 UI Thread (Main Thread)

Le thread principal d'Android. Il gère :
- le rendu des vues (`draw`, `measure`, `layout`)
- les événements utilisateur (`onClick`, `onTouch`)

> Si le UI Thread est bloqué plus de **5 secondes** → Android affiche le dialogue **ANR** (Application Not Responding).

### 4.2 Worker Thread

Tout thread secondaire créé par le développeur. Il peut exécuter des opérations longues **sans bloquer l'UI**, mais **ne peut pas modifier les vues**.

Tentative directe → exception :
```
android.view.ViewRootImpl$CalledFromWrongThreadException:
Only the original thread that created a view hierarchy can touch its views.
```

### 4.3 Mécanismes de communication Thread → UI

| Mécanisme | Syntaxe | Usage |
|---|---|---|
| `View.post()` | `view.post(() -> { ... })` | Simple, sur une vue existante |
| `Handler` | `new Handler(Looper.getMainLooper()).post(...)` | Plus flexible, délais, annulation |
| `AsyncTask` | `doInBackground` → `onProgressUpdate` | Pédagogique (déprécié API 30) |
| `runOnUiThread` | `activity.runOnUiThread(() -> { ... })` | Depuis une Activity |

### 4.4 Cycle de vie d'une AsyncTask

```
      [UI Thread]          [Worker Thread]       [UI Thread]
  onPreExecute()  ──►  doInBackground()  ──►  onPostExecute()
                              │
                    publishProgress(i)
                              │
                              ▼
                    onProgressUpdate()   [UI Thread]
```

---

## Étape 0 — Ce que l'application doit faire

1. Un bouton **"Lancer traitement"** démarre une tâche longue en arrière-plan.
2. Une `ProgressBar` progresse de **0 % à 100 %** en temps réel.
3. Un `TextView` affiche `"Chargement... X%"` à chaque étape.
4. Un bouton **"Test UI"** affiche un **Toast** instantanément → prouve que l'UI n'est pas bloquée.
5. À la fin : un message `"Terminé !"` s'affiche et le bouton se réactive.

---

## Étape 1 — Créer le projet

1. Android Studio → **New Project** → *Empty Activity*
2. Nom : `Lab8Threads` | Package : `com.example.lab8threads` | Language : **Java** | Min SDK : **API 21**
3. Cliquer sur **Finish**

### `build.gradle` (module app)

```groovy
android {
    compileSdk 34
    defaultConfig {
        minSdk 21
        targetSdk 34
    }
}

dependencies {
    implementation 'androidx.appcompat:appcompat:1.6.1'
    implementation 'com.google.android.material:material:1.11.0'
    implementation 'com.github.bumptech.glide:glide:4.16.0'
    annotationProcessor 'com.github.bumptech.glide:compiler:4.16.0'
}
```

### `AndroidManifest.xml`

```xml
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    package="com.example.lab8threads">

    <uses-permission android:name="android.permission.INTERNET" />

    <application
        android:allowBackup="true"
        android:label="@string/app_name"
        android:theme="@style/Theme.AppCompat.Light.DarkActionBar">

        <activity
            android:name=".MainActivity"
            android:exported="true">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>

    </application>
</manifest>
```

---

## Étape 2 — Créer l'interface (XML)

### `res/layout/activity_main.xml`

```xml
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    android:gravity="center_horizontal"
    android:padding="24dp">

    <TextView
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="LAB 8 — Threads &amp; AsyncTask"
        android:textSize="20sp"
        android:textStyle="bold"
        android:layout_marginBottom="32dp" />

    <!-- Statut -->
    <TextView
        android:id="@+id/tvStatus"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="En attente..."
        android:textSize="16sp"
        android:layout_marginBottom="12dp" />

    <!-- Barre de progression -->
    <ProgressBar
        android:id="@+id/progressBar"
        style="?android:attr/progressBarStyleHorizontal"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:max="100"
        android:progress="0"
        android:layout_marginBottom="24dp" />

    <!-- Bouton principal -->
    <Button
        android:id="@+id/btnLancer"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Lancer traitement"
        android:layout_marginBottom="12dp" />

    <!-- Bouton test UI -->
    <Button
        android:id="@+id/btnTestUI"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Test UI (Toast)"
        android:layout_marginBottom="24dp" />

    <!-- Image résultat -->
    <ImageView
        android:id="@+id/imageView"
        android:layout_width="200dp"
        android:layout_height="200dp"
        android:visibility="gone"
        android:scaleType="centerCrop" />

</LinearLayout>
```

---

## Étape 3 — Préparer une image à afficher

### Option A — Image locale

Copier une image `result.jpg` dans `res/drawable/`, puis :

```java
imageView.setImageResource(R.drawable.result);
```

### Option B — Image distante (Glide)

```java
Glide.with(this)
     .load("https://picsum.photos/400/400")
     .into(imageView);
```

> L'option B simule mieux un vrai chargement réseau.

---

## Étape 4 — Code Java étape par étape

### 4.1 Erreur à éviter — approche bloquante

```java
// ❌ MAUVAIS : Thread.sleep() sur le UI Thread → ANR
btnLancer.setOnClickListener(v -> {
    for (int i = 0; i <= 100; i++) {
        try { Thread.sleep(50); } catch (InterruptedException e) {}
        progressBar.setProgress(i);  // risque CalledFromWrongThreadException
    }
});
```

---

### 4.2 Version 1 — Thread + `View.post()`

```java
btnLancer.setOnClickListener(v -> {
    btnLancer.setEnabled(false);
    progressBar.setProgress(0);
    imageView.setVisibility(View.GONE);

    new Thread(() -> {
        for (int i = 0; i <= 100; i++) {
            try { Thread.sleep(50); } catch (InterruptedException e) { break; }

            final int progress = i;
            progressBar.post(() -> {
                progressBar.setProgress(progress);
                tvStatus.setText("Chargement... " + progress + "%");
            });
        }

        progressBar.post(() -> {
            tvStatus.setText("Terminé !");
            imageView.setVisibility(View.VISIBLE);
            imageView.setImageResource(R.drawable.result);
            btnLancer.setEnabled(true);
        });

    }).start();
});
```

---

### 4.3 Version 2 — Thread + `Handler`

```java
Handler handler = new Handler(Looper.getMainLooper());

btnLancer.setOnClickListener(v -> {
    btnLancer.setEnabled(false);
    progressBar.setProgress(0);
    imageView.setVisibility(View.GONE);

    new Thread(() -> {
        for (int i = 0; i <= 100; i++) {
            try { Thread.sleep(50); } catch (InterruptedException e) { break; }

            final int progress = i;
            handler.post(() -> {
                progressBar.setProgress(progress);
                tvStatus.setText("Chargement... " + progress + "%");
            });
        }

        handler.post(() -> {
            tvStatus.setText("Terminé !");
            imageView.setVisibility(View.VISIBLE);
            imageView.setImageResource(R.drawable.result);
            btnLancer.setEnabled(true);
        });

    }).start();
});
```

---

### 4.4 Version 3 — AsyncTask (pédagogique)

> ⚠️ Déprécié depuis API 30. Utilisation pédagogique uniquement.

```java
private class TraitementTask extends AsyncTask<Void, Integer, Void> {

    @Override
    protected void onPreExecute() {
        // UI Thread — avant la tâche
        btnLancer.setEnabled(false);
        progressBar.setProgress(0);
        imageView.setVisibility(View.GONE);
        tvStatus.setText("Démarrage...");
    }

    @Override
    protected Void doInBackground(Void... voids) {
        // Worker Thread — tâche longue
        for (int i = 0; i <= 100; i++) {
            try { Thread.sleep(50); } catch (InterruptedException e) { break; }
            publishProgress(i);
        }
        return null;
    }

    @Override
    protected void onProgressUpdate(Integer... values) {
        // UI Thread — mise à jour progression
        int p = values[0];
        progressBar.setProgress(p);
        tvStatus.setText("Chargement... " + p + "%");
    }

    @Override
    protected void onPostExecute(Void result) {
        // UI Thread — fin de tâche
        tvStatus.setText("Terminé !");
        imageView.setVisibility(View.VISIBLE);
        imageView.setImageResource(R.drawable.result);
        btnLancer.setEnabled(true);
    }
}
```

Lancement :

```java
btnLancer.setOnClickListener(v -> new TraitementTask().execute());
```

---

### 4.5 `MainActivity.java` complet (version finale Handler)

```java
package com.example.lab8threads;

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

    private TextView   tvStatus;
    private ProgressBar progressBar;
    private ImageView  imageView;
    private Button     btnLancer;
    private Button     btnTestUI;

    private final Handler handler = new Handler(Looper.getMainLooper());

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        tvStatus    = findViewById(R.id.tvStatus);
        progressBar = findViewById(R.id.progressBar);
        imageView   = findViewById(R.id.imageView);
        btnLancer   = findViewById(R.id.btnLancer);
        btnTestUI   = findViewById(R.id.btnTestUI);

        btnLancer.setOnClickListener(v -> lancerTraitement());

        btnTestUI.setOnClickListener(v ->
            Toast.makeText(this, "UI fluide ✓", Toast.LENGTH_SHORT).show()
        );
    }

    private void lancerTraitement() {
        btnLancer.setEnabled(false);
        progressBar.setProgress(0);
        imageView.setVisibility(View.GONE);
        tvStatus.setText("Démarrage...");

        new Thread(() -> {
            for (int i = 0; i <= 100; i++) {
                try { Thread.sleep(50); } catch (InterruptedException e) { break; }

                final int progress = i;
                handler.post(() -> {
                    progressBar.setProgress(progress);
                    tvStatus.setText("Chargement... " + progress + "%");
                });
            }

            handler.post(() -> {
                tvStatus.setText("Terminé !");
                imageView.setVisibility(View.VISIBLE);
                imageView.setImageResource(R.drawable.result);
                btnLancer.setEnabled(true);
            });

        }).start();
    }
}
```

---

## Étape 5 — Test (validation)

### Checklist fonctionnelle

- [ ] Cliquer **"Lancer traitement"** → la `ProgressBar` progresse de 0 à 100 %
- [ ] Pendant le chargement, cliquer **"Test UI"** → le Toast s'affiche **immédiatement** (UI non bloquée)
- [ ] Le `TextView` affiche `"Chargement... X%"` en temps réel
- [ ] L'image s'affiche à la fin
- [ ] Le bouton **"Lancer traitement"** se réactive
- [ ] Aucun crash dans **Logcat**

### Test d'erreur volontaire

Modifier temporairement pour accéder à une vue directement depuis le Worker Thread :

```java
new Thread(() -> {
    tvStatus.setText("Test direct"); // ❌ → CalledFromWrongThreadException
}).start();
```

Observer le crash dans Logcat → filtre `FATAL EXCEPTION`.

---

## Étape 5 (bis) — Comparaison des approches

| Approche | UI bloquée ? | Thread-safe ? | Recommandé ? |
|---|---|---|---|
| `Thread.sleep()` sur UI Thread | ✅ Oui → **ANR** | ❌ | ❌ Jamais |
| `Thread` + `View.post()` | ❌ Non | ✅ | ✅ Simple |
| `Thread` + `Handler` | ❌ Non | ✅ | ✅ Flexible |
| `runOnUiThread()` | ❌ Non | ✅ | ✅ Dans Activity |
| `AsyncTask` | ❌ Non | ✅ | ⚠️ Déprécié API 30 |
| `ExecutorService` + `Handler` | ❌ Non | ✅ | ✅ Production |

---

## Résumé

```
[Bouton cliqué]  →  UI Thread
                        │
                   new Thread(() -> {
                        │   Thread.sleep(50) × 100
                        │   publishProgress / handler.post()
                        │        │
                        │   [UI Thread] progressBar.setProgress()
                        │              tvStatus.setText()
                        │
                   }).start()
```

> **Règle unique à retenir :** toute modification d'une vue Android doit se faire sur le **UI Thread**, via `View.post()`, `Handler`, `runOnUiThread()`, ou `onProgressUpdate()`.
