## Overview
`ParseImageView` is a android UI widget which allows you to load image stored in `ParseFile` easily.

## Usage
1. Import and config Parse as described in [README.md](https://github.com/ParsePlatform/ParseUI-Android/blob/master/README.md).
2. Add `ParseImageView` to your app's layout xml file, for example

    ```xml
    <LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        <com.parse.ParseImageView
            android:id="@+id/parse_image_view"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"/>
    </LinearLayout>
    ```
3. In your app's activity, inflate `ParseImageView`, get the `ParseFile` which stores the image file and load the image.

    ```java
    ParseFile parseFile = parseObject.getParseFile("image");
    ParseImageView parseImageView = (ParseImageView)findViewById(R.id.parse_image_view);
    parseImageView.setParseFile(parseFile);
    parseImageView.loadInBackground();
    ```

## Documentation
For complete details about this library project, please see our [documentation](https://www.parse.com/docs/android/guide#user-interface-parseloginui) on the Parse website.