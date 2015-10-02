## Overview
`ParseQueryAdapter` is an ListAdapter implementation powered by ParseQuery. It provides a layer of abstraction and allows you to easily display data from one of your Parse classes in your ListAdapterView of choice.

## Usage
1. Import and config Parse as described in [README.md](https://github.com/ParsePlatform/ParseUI-Android/blob/master/README.md).

2. Instantiate a `ParseQueryAdapter` and custom it as necessary.

    ```java
    // Initialize a ParseQueryAdapter
    ParseQueryAdapter<ParseObject> adapter = new ParseQueryAdapter<ParseObject>(this, "Instrument");
    // Custom ParseQueryAdapter, for all ParseQueryAdapter setting please check our doc
    adapter.setTextKey("name");
    adapter.setImageKey("photo");
    ```

3. Set the new Adapter on your `AdapterView` with `setAdapter()`.

    ```java
    ListView listView = (ListView) findViewById(R.id.listview);
    listView.setAdapter(adapter);
    ```

## Documentation

For complete details about this library project, please see our [documentation](https://www.parse.com/docs/android/guide#user-interface-parseloginui) on the Parse website.