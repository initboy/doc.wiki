> 1.MVVM基础

配置
``` groovy
plugins {
    id 'com.android.application'
    id 'kotlin-android'
    id 'kotlin-android-extensions'
    id 'kotlin-kapt'
}

android {
    compileSdkVersion 30
    buildToolsVersion "30.0.1"

    defaultConfig {
        applicationId "com.abala.jetpack"
        minSdkVersion 19
        targetSdkVersion 30
        versionCode 1
        versionName "1.0"

        testInstrumentationRunner "androidx.test.runner.AndroidJUnitRunner"
    }

    buildTypes {
        release {
            minifyEnabled false
            proguardFiles getDefaultProguardFile('proguard-android-optimize.txt'), 'proguard-rules.pro'
        }
    }
    compileOptions {
        sourceCompatibility JavaVersion.VERSION_1_8
        targetCompatibility JavaVersion.VERSION_1_8
    }
    kotlinOptions {
        jvmTarget = '1.8'
    }

    dataBinding {
        enabled true
    }
}
kapt {
    generateStubs = true
}
dependencies {
    implementation "org.jetbrains.kotlin:kotlin-stdlib:$kotlin_version"
    implementation 'androidx.core:core-ktx:1.2.0'
    implementation 'androidx.appcompat:appcompat:1.1.0'
    implementation 'com.google.android.material:material:1.1.0'
    implementation 'androidx.constraintlayout:constraintlayout:1.1.3'
    testImplementation 'junit:junit:4.+'
    androidTestImplementation 'androidx.test.ext:junit:1.1.1'
    androidTestImplementation 'androidx.test.espresso:espresso-core:3.2.0'
    //com.android.databinding:compiler已被弃用，改为androidx.databinding:databinding-compiler 其版本号与classpath "com.android.tools.build:gradle:4.2.2"保持一致
    kapt "com.android.databinding:compiler:2.3.0"
}
```

Model

``` kotlin
package com.abala.jetpack.mvvm.model

class Checkerboard {
    private val palaces = Array(3) {
        Array(3) {
            Palace()
        }
    }
    var winner: Player? = null
    var chessPlayer: Player = Player.RED
    var gameState: GameState? = null

    init {
        reset()
    }

    fun reset() {
        winner = null
        chessPlayer = Player.RED
        gameState = GameState.PLAYING
        resetCheckerboard()
    }

    private fun resetCheckerboard() {
        for (x in 0 until 3) {
            for (y in 0 until 3) {
                palaces[x][y] = Palace()
            }
        }
    }

     fun done(x: Int, y: Int): Player? {
        var currentPlayer: Player? = null
        if (isPalaceCanDone(x, y)) {
            palaces[x][y].player = chessPlayer
            currentPlayer = chessPlayer
            if (isChessCompleted(chessPlayer, x, y)) {
                winner = chessPlayer
                gameState = GameState.COMPLETED
            } else {
                roleExchange()
            }
        }
        return currentPlayer
    }

    private fun isChessCompleted(player: Player, x: Int, y: Int): Boolean {
        return (palaces[x][0].player === player // 3-行
                && palaces[x][1].player === player
                && palaces[x][2].player === player)
                || (palaces[0][y].player === player // 3-列
                && palaces[1][y].player === player
                && palaces[2][y].player === player)
                || (x == y // 3-对角线
                && palaces[0][0].player === player
                && palaces[1][1].player === player
                && palaces[2][2].player === player)
                || (x + y == 2 // 3-反对角线
                && palaces[0][2].player === player
                && palaces[1][1].player === player
                && palaces[2][0].player === player)
    }

    private fun roleExchange() {
        chessPlayer = if (chessPlayer == Player.RED) Player.BLACK else Player.RED
    }

    private fun isPalaceCanDone(x: Int, y: Int): Boolean {
        if (gameState == GameState.COMPLETED) {
            return false
        } else if (isPalaceDone(x, y)) {
            return false
        }
        return true
    }

    private fun isPalaceDone(x: Int, y: Int): Boolean {
        return palaces[x][y].player != null
    }

}


package com.abala.jetpack.mvvm.model

enum class GameState {
    PLAYING, COMPLETED
}

package com.abala.jetpack.mvvm.model

enum class Player {
    BLACK, RED
}

package com.abala.jetpack.mvvm.model

data class Palace(var player: Player? = null)
```

View

``` kotlin
package com.abala.jetpack.mvvm.view

import androidx.appcompat.app.AppCompatActivity
import android.os.Bundle
import android.view.Menu
import android.view.MenuItem
import androidx.databinding.DataBindingUtil
import com.abala.jetpack.R
import com.abala.jetpack.databinding.ActivityNinePalaceGameBinding
import com.abala.jetpack.mvvm.viewmodel.PalaceViewModel

class NinePalaceGameActivity : AppCompatActivity() {
    val palaceViewModel = PalaceViewModel()
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        val dataBinding: ActivityNinePalaceGameBinding = DataBindingUtil.setContentView(this, R.layout.activity_nine_palace_game)
        dataBinding.palaceViewModel = palaceViewModel
    }

    override fun onCreateOptionsMenu(menu: Menu?): Boolean {
        menuInflater.inflate(R.menu.reset, menu)
        return true
    }

    override fun onOptionsItemSelected(item: MenuItem): Boolean {
        return when (item.itemId) {
            R.id.action_reset -> {
                palaceViewModel.onResetClick()
                true
            }
            else -> super.onOptionsItemSelected(item)
        }
    }
}
```

ViewModel

``` kotlin

package com.abala.jetpack.mvvm.viewmodel

import androidx.databinding.ObservableArrayMap
import androidx.databinding.ObservableField
import com.abala.jetpack.mvvm.model.Checkerboard
import com.abala.jetpack.mvvm.model.Player

class PalaceViewModel {
    var checkerboard: Checkerboard? = null
    val palaces = ObservableArrayMap<String, String>()
    val winner = ObservableField<String>()

    init {
        checkerboard = Checkerboard()
    }

    fun clickView(v:View?){
        //在xml的调用方式为android:onClick="@{viewModel::clickView}"
    }

    fun onResetClick() {
        checkerboard?.reset()
        winner.set(null)
        palaces.clear()
    }


    fun onPalaceClick(x: Int, y: Int) {
        val player: Player? = checkerboard?.done(x, y)
        if (player != null) {
            palaces["$x$y"] = player.toString()
            val result = "对弈胜方： " + (checkerboard?.winner?.toString() ?: "未分胜负")
            winner.set(result)
        }
    }
}

```

XML

``` kotlin
<?xml version="1.0" encoding="utf-8"?>
<layout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools">

    <data>

        <variable
            name="palaceViewModel"
            type="com.abala.jetpack.mvvm.viewmodel.PalaceViewModel" />
    </data>

    <androidx.constraintlayout.widget.ConstraintLayout
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        tools:context=".mvvm.view.NinePalaceGameActivity">

        <GridLayout
            android:id="@+id/checkerboard"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:columnCount="3"
            android:rowCount="3"
            app:layout_constraintBottom_toTopOf="@id/play_chess"
            app:layout_constraintEnd_toEndOf="parent"
            app:layout_constraintStart_toStartOf="parent"
            app:layout_constraintTop_toTopOf="parent">

            <Button
                style="@style/checkerboard_grid"
                android:onClick="@{()->palaceViewModel.onPalaceClick(0,0)}"
                android:text='@{palaceViewModel.palaces["00"]}' />

            <Button
                style="@style/checkerboard_grid"
                android:onClick="@{()->palaceViewModel.onPalaceClick(0,1)}"
                android:text='@{palaceViewModel.palaces["01"]}'/>

            <Button
                style="@style/checkerboard_grid"
                android:onClick="@{()->palaceViewModel.onPalaceClick(0,2)}"
                android:text='@{palaceViewModel.palaces["02"]}' />

            <Button
                style="@style/checkerboard_grid"
                android:onClick="@{()->palaceViewModel.onPalaceClick(1,0)}"
                android:text='@{palaceViewModel.palaces["10"]}' />

            <Button
                style="@style/checkerboard_grid"
                android:onClick="@{()->palaceViewModel.onPalaceClick(1,1)}"
                android:text='@{palaceViewModel.palaces["11"]}'/>

            <Button
                style="@style/checkerboard_grid"
                android:onClick="@{()->palaceViewModel.onPalaceClick(1,2)}"
                android:text='@{palaceViewModel.palaces["12"]}'/>

            <Button
                style="@style/checkerboard_grid"
                android:onClick="@{()->palaceViewModel.onPalaceClick(2,0)}"
                android:text='@{palaceViewModel.palaces["20"]}'/>

            <Button
                style="@style/checkerboard_grid"
                android:onClick="@{()->palaceViewModel.onPalaceClick(2,1)}"
                android:text='@{palaceViewModel.palaces["21"]}' />

            <Button
                style="@style/checkerboard_grid"
                android:onClick="@{()->palaceViewModel.onPalaceClick(2,2)}"
                android:text='@{palaceViewModel.palaces["22"]}'/>

        </GridLayout>

        <TextView
            android:id="@+id/play_chess"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:text='@{palaceViewModel.winner}'
            app:layout_constraintBottom_toBottomOf="parent"
            app:layout_constraintEnd_toEndOf="parent"
            app:layout_constraintStart_toStartOf="parent"
            app:layout_constraintTop_toBottomOf="@id/checkerboard" />

    </androidx.constraintlayout.widget.ConstraintLayout>

</layout>
```