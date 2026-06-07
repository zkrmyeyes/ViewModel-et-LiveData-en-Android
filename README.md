# 🏗️ LAB 18 — ViewModel et LiveData en Android

> **Cours :** Programmation Mobile — Android avec Java  
> **Projet :** `ViewModelLiveDataDemoEnrichi`  
> **Niveau :** Intermédiaire — Avancé  
> **Durée estimée :** ~50 minutes

---

## 🎯 Objectifs

Dans ce lab, vous allez :

- ✅ Comprendre **pourquoi** une variable classique est perdue à chaque rotation d'écran
- ✅ Voir concrètement la **limite de `onSaveInstanceState()`** (ancienne méthode)
- ✅ Maîtriser **ViewModel** (survit automatiquement à la destruction/re-création de l'Activity)
- ✅ Maîtriser **LiveData** (lifecycle-aware : met à jour l'UI seulement quand l'Activity est active)
- ✅ Découvrir les concepts internes : `LifecycleOwner`, `Observer`, `ViewModelStore`, `MutableLiveData` vs `LiveData`, `setValue` vs `postValue`
- ✅ Tester des scénarios réels : rotation multiple, changement de thème, kill processus, thread background
- ✅ Appliquer les **meilleures pratiques Android 2026** (Jetpack `2.10.0` stable)

---

## 🧠 Théorie — À lire avant de coder

### Ce qui se passe lors d'une rotation d'écran

```
Rotation détectée
      │
      ▼
onSaveInstanceState()   ← ancienne méthode, limitée aux types primitifs
      │
      ▼
onDestroy()             ← Activity détruite, toutes les variables perdues
      │
      ▼
onCreate()              ← nouvelle Activity créée from scratch
      │
      ▼
onRestoreInstanceState() ← restitution manuelle (si onSaveInstanceState utilisée)
```

### Pourquoi ViewModel résout ce problème

| Composant | Rôle |
|-----------|------|
| **ViewModel** | Stocké dans le `ViewModelStore` lié au `LifecycleOwner`. Survit à la rotation ET à la destruction temporaire de l'Activity |
| **LiveData** | Observable qui respecte le cycle de vie. Met à jour l'UI **uniquement** si l'Activity est en état `STARTED` ou `RESUMED` → zéro crash, zéro memory leak |
| **MutableLiveData** | Version modifiable de `LiveData`, utilisée exclusivement dans le ViewModel |

> 💡 C'est le fondement de **MVVM (Model-View-ViewModel)** recommandé par Google depuis 2018.

---

## 🗂️ Structure du projet

```
ViewModelLiveDataDemoEnrichi/
├── app/
│   ├── src/
│   │   └── main/
│   │       ├── java/com/example/viewmodellivedatademoenrichi/
│   │       │   ├── MainActivity.java
│   │       │   └── CounterViewModel.java
│   │       ├── res/
│   │       │   └── layout/
│   │       │       └── activity_main.xml
│   │       └── AndroidManifest.xml
│   └── build.gradle
└── README.md
```

---

## 🚀 Étapes de réalisation

### Étape 1 — Créer le projet + Ajouter les dépendances *(5 min — OBLIGATOIRE)*

1. `New Project → Empty Activity`
2. Remplissez les champs :

| Champ | Valeur |
|-------|--------|
| Nom du projet | `ViewModelLiveDataDemoEnrichi` |
| Language | `Java` |
| Minimum SDK | `API 24` |

3. Ouvrez `build.gradle (Module : app)` et ajoutez dans `dependencies` :

```groovy
def lifecycle_version = "2.10.0"  // version stable officielle 2026

implementation "androidx.lifecycle:lifecycle-viewmodel:$lifecycle_version"
implementation "androidx.lifecycle:lifecycle-livedata:$lifecycle_version"
```

4. Cliquez **Sync Now**

> ⚠️ Sans ces dépendances, `ViewModel` et `LiveData` ne sont pas disponibles. La version `2.10.0` inclut toutes les optimisations pour Android 15/16.

---

### Partie 1 — Version SANS ViewModel/LiveData *(12 min)*

> 🎯 **But :** Reproduire le problème classique pour mieux comprendre la solution.

#### Layout `activity_main.xml`

```xml
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:gravity="center"
    android:orientation="vertical"
    android:padding="24dp">

    <TextView
        android:id="@+id/tvCount"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="0"
        android:textSize="80sp"
        android:layout_marginBottom="32dp"/>

    <Button
        android:id="@+id/btnIncrement"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="INCRÉMENTER"/>

    <Button
        android:id="@+id/btnDecrement"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="DÉCRÉMENTER"/>

    <Button
        android:id="@+id/btnReset"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="RÉINITIALISER"/>

</LinearLayout>
```

<details>
<summary>📄 <strong>MainActivity.java — Version classique (le problème)</strong></summary>

```java
package com.example.viewmodellivedatademoenrichi;

import android.os.Bundle;
import android.widget.Button;
import android.widget.TextView;
import androidx.appcompat.app.AppCompatActivity;

public class MainActivity extends AppCompatActivity {

    private int count = 0;  // ← Variable d'instance classique → PERDUE à la rotation !
    private TextView tvCount;
    private Button btnIncrement, btnDecrement, btnReset;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        tvCount = findViewById(R.id.tvCount);
        btnIncrement = findViewById(R.id.btnIncrement);
        btnDecrement = findViewById(R.id.btnDecrement);
        btnReset = findViewById(R.id.btnReset);

        // Restauration manuelle (ancienne méthode)
        if (savedInstanceState != null) {
            count = savedInstanceState.getInt("count_key", 0);
        }
        updateUI();

        btnIncrement.setOnClickListener(v -> { count++; updateUI(); });
        btnDecrement.setOnClickListener(v -> { count--; updateUI(); });
        btnReset.setOnClickListener(v -> { count = 0; updateUI(); });
    }

    private void updateUI() {
        tvCount.setText(String.valueOf(count));
    }

    // Méthode obligatoire pour survivre à la rotation (mais limitée !)
    @Override
    protected void onSaveInstanceState(Bundle outState) {
        super.onSaveInstanceState(outState);
        outState.putInt("count_key", count);  // seulement int, pas d'objet complexe
        // Limitation : ne marche pas pour LiveData, Room, threads, etc.
    }
}
```

</details>

> 🔴 **Démonstration du problème :** Lancez → incrémentez 10 fois → tournez l'écran (`Ctrl+F11`) → compteur revient à **0**. C'est exactement le problème que tout développeur Android rencontrait avant Jetpack.

---

### Partie 2 — Version AVEC ViewModel + LiveData *(20 min)*

#### 2.1 — Créer `CounterViewModel.java`

<details>
<summary>📄 <strong>CounterViewModel.java — Code complet</strong></summary>

```java
package com.example.viewmodellivedatademoenrichi;

import androidx.lifecycle.LiveData;
import androidx.lifecycle.MutableLiveData;
import androidx.lifecycle.ViewModel;

public class CounterViewModel extends ViewModel {

    // MutableLiveData = modifiable depuis le ViewModel uniquement
    private final MutableLiveData<Integer> countLiveData = new MutableLiveData<>();

    public CounterViewModel() {
        countLiveData.setValue(0);  // Valeur initiale (appelée une seule fois)
    }

    public void increment() {
        Integer current = countLiveData.getValue();
        if (current != null) {
            countLiveData.setValue(current + 1);  // met à jour tous les observers
        }
    }

    public void decrement() {
        Integer current = countLiveData.getValue();
        if (current != null) {
            countLiveData.setValue(current - 1);
        }
    }

    public void reset() {
        countLiveData.setValue(0);
    }

    // Getter exposé à l'Activity en lecture seule (bonne pratique)
    public LiveData<Integer> getCount() {
        return countLiveData;  // LiveData, pas MutableLiveData → l'Activity ne peut pas modifier
    }
}
```

</details>

#### 🔍 Explication des éléments clés

| Élément | Rôle |
|---------|------|
| `extends ViewModel` | Android conserve cette instance dans le `ViewModelStore` de l'Activity, même après `onDestroy` |
| `MutableLiveData` | Modifiable **uniquement** dans le ViewModel (sécurité architecturale) |
| `LiveData` (getter) | Exposé à l'Activity en **lecture seule** — l'UI ne peut pas modifier les données directement |
| `setValue()` | À appeler depuis le **thread principal** uniquement |
| Pas de `onSaveInstanceState` | Le ViewModel gère tout automatiquement |

---

#### 2.2 — Refactoriser `MainActivity.java`

<details>
<summary>📄 <strong>MainActivity.java — Version ViewModel + LiveData</strong></summary>

```java
package com.example.viewmodellivedatademoenrichi;

import android.os.Bundle;
import android.widget.Button;
import android.widget.TextView;
import androidx.appcompat.app.AppCompatActivity;
import androidx.lifecycle.Observer;
import androidx.lifecycle.ViewModelProvider;

public class MainActivity extends AppCompatActivity {

    private CounterViewModel viewModel;
    private TextView tvCount;
    private Button btnIncrement, btnDecrement, btnReset;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        tvCount = findViewById(R.id.tvCount);
        btnIncrement = findViewById(R.id.btnIncrement);
        btnDecrement = findViewById(R.id.btnDecrement);
        btnReset = findViewById(R.id.btnReset);

        // 1. Récupération (ou création) du ViewModel
        // ViewModelProvider lie le ViewModel au Lifecycle de cette Activity
        viewModel = new ViewModelProvider(this).get(CounterViewModel.class);

        // 2. Observation du LiveData (lifecycle-aware)
        // L'observer est appelé UNIQUEMENT si l'Activity est en STARTED ou RESUMED
        viewModel.getCount().observe(this, new Observer<Integer>() {
            @Override
            public void onChanged(Integer newCount) {
                tvCount.setText(String.valueOf(newCount));  // mise à jour automatique !
            }
        });

        // 3. Les boutons délèguent toute la logique au ViewModel (séparation View / Logic)
        btnIncrement.setOnClickListener(v -> viewModel.increment());
        btnDecrement.setOnClickListener(v -> viewModel.decrement());
        btnReset.setOnClickListener(v -> viewModel.reset());
    }
}
```

</details>

#### 🔍 La magie expliquée

| Élément | Rôle |
|---------|------|
| `new ViewModelProvider(this)` | Utilise le `ViewModelStoreOwner` de l'Activity pour retrouver ou créer le ViewModel |
| `.observe(this, ...)` | L'observer est **automatiquement supprimé** quand l'Activity est détruite → zéro memory leak |
| Rotation | Nouvelle Activity créée, **mais même instance de ViewModel** → données intactes |
| Pas de `onSaveInstanceState` | Plus nécessaire pour les données gérées par le ViewModel |

---

### Tests approfondis *(10 min — à faire absolument)*

| # | Test | Résultat attendu |
|---|------|-----------------|
| 1 | Incrémentez 15 fois → rotation (`Ctrl+F11`) | Compteur **intact** après rotation ✅ |
| 2 | Rotation + changement de thème sombre/clair | Compteur **intact** ✅ |
| 3 | `adb shell am kill com.example.viewmodellivedatademoenrichi` → relancez | Compteur persistent ✅ |
| 4 | Commentez `.observe(...)` dans MainActivity | UI ne se met **plus** à jour automatiquement ❌ |

---

## ⚖️ Tableau comparatif — Sans vs Avec

| Critère | Version SANS *(Partie 1)* | Version AVEC *(Partie 2)* |
|---------|--------------------------|--------------------------|
| Survie à la rotation | ❌ Non (sauf `onSaveInstanceState`) | ✅ Oui (`ViewModelStore`) |
| Mise à jour UI automatique | ❌ Manuelle | ✅ Oui (`LiveData` + `Observer`) |
| Gestion thread principal | ⚠️ Risque de crash | ✅ `setValue`/`postValue` sécurisé |
| Code propre (MVVM) | ❌ Logique mélangée dans l'Activity | ✅ Séparé (ViewModel = logique) |
| Support objets complexes | ❌ Non (`onSaveInstanceState` = primitifs) | ✅ Oui (`LiveData` accepte tout) |
| Lifecycle-aware | ❌ Non | ✅ Pas de mise à jour quand détruit |
| Memory leaks | ⚠️ Possibles | ✅ Zéro leak (auto-unsubscribe) |

---

## 💡 Bonus Avancés

### Bonus 1 — `postValue` depuis un thread background

Ajoutez dans `CounterViewModel.java` :

```java
public void incrementFromBackground() {
    new Thread(() -> {
        Integer current = countLiveData.getValue();
        if (current != null) {
            // postValue = safe depuis n'importe quel thread (contrairement à setValue)
            countLiveData.postValue(current + 1);
        }
    }).start();
}
```

> ⚠️ Règle : `setValue()` → thread principal uniquement. `postValue()` → n'importe quel thread.

### Bonus 2 — `SavedStateHandle` (persistance après kill processus)

Pour survivre à un kill total du processus, utilisez `SavedStateHandle` :

```java
public class CounterViewModel extends ViewModel {

    private final SavedStateHandle savedStateHandle;
    private final MutableLiveData<Integer> countLiveData = new MutableLiveData<>();

    public CounterViewModel(SavedStateHandle handle) {
        this.savedStateHandle = handle;
        Integer saved = savedStateHandle.get("count");
        countLiveData.setValue(saved != null ? saved : 0);
    }

    public void increment() {
        Integer current = countLiveData.getValue();
        if (current != null) {
            int newValue = current + 1;
            countLiveData.setValue(newValue);
            savedStateHandle.set("count", newValue);  // persistance totale
        }
    }

    // ... reste inchangé
}
```

Puis dans `MainActivity.java`, remplacez le `ViewModelProvider` :

```java
viewModel = new ViewModelProvider(
    this,
    SavedStateViewModelFactory.createFrom(this)
).get(CounterViewModel.class);
```

---

## 📋 Prérequis

- Android Studio Electric Eel ou supérieur
- JDK 11+
- Émulateur ou appareil Android **API 24 minimum**
- Dépendances Jetpack Lifecycle `2.10.0` (voir Étape 1)

---

## ✅ Résultat attendu

- Le compteur **survit à la rotation** d'écran sans `onSaveInstanceState`
- L'UI se met à jour **automatiquement** via `LiveData` + `Observer`
- **Aucune fuite mémoire** — l'observer se supprime seul à la destruction de l'Activity
- Code propre : l'Activity ne contient **aucune logique métier**

---

## 🏁 Conclusion

Vous venez de maîtriser le **cœur de l'architecture Android moderne** !

```
Avant Jetpack          →    Après Jetpack
───────────────────────────────────────────
Rotation = perte data  →    ViewModel = données persistantes
updateUI() manuel      →    LiveData = UI toujours à jour
Code mélangé           →    MVVM = code propre et testable
Memory leaks possibles →    Observer auto-supprimé = zéro leak
```

C'est exactement ce qu'utilisent toutes les apps professionnelles (**Spotify**, **Netflix**, **Google apps**…).

Ce lab est la **base de MVVM + Jetpack**. Vous pouvez maintenant l'appliquer à n'importe quelle app : liste, formulaire, compteur GPS, données réseau, etc.

---

## 🔗 Liens utiles

- [Documentation officielle ViewModel](https://developer.android.com/topic/libraries/architecture/viewmodel)
- [Documentation officielle LiveData](https://developer.android.com/topic/libraries/architecture/livedata)
- [Guide architecture Android (Google)](https://developer.android.com/topic/architecture)

---

*Lab réalisé dans le cadre du cours **Programmation Mobile : Android avec Java***