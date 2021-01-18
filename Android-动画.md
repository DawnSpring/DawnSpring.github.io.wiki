# 种类
帧动画、补间动画、属性动画
## 帧动画
每帧动画取决于UI资源，eg:
```
<?xml version="1.0" encoding="utf-8"?>
<animation-list xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_height="wrap_content"
    android:layout_width="wrap_content">
    <item
        android:drawable="@drawable/s_1"
        android:duration="100" />
    <item
        android:drawable="@drawable/s_2"
        android:duration="100" />
    <item
        android:drawable="@drawable/s_3"
        android:duration="100" />
</animation-list>
```
使用：
```
 <ImageView
        android:id="@+id/iv_frame_anim"
        android:layout_width="100dp"
        android:layout_height="100dp"
        app:layout_constraintLeft_toLeftOf="parent"
        app:layout_constraintTop_toTopOf="parent"
        android:layout_marginLeft="50dp"
        android:layout_marginTop="200dp"
        android:src="@drawable/frame_anim1"/>
```
```
//iv_frame_anim.setImageDrawable(resources.getDrawable(R.drawable.frame_anim1)) //setImageDrawable(R.drawable.frame_anim1)
 var animationImag1Drawable = (iv_frame_anim.drawable as AnimationDrawable).also {
            it.start()
 }
```