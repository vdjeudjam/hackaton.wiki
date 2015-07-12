Welcome to the hackaton wiki!

This wiki gives a documentation of the functionalities of Taverna Mobile. Taverna Mobile is an android based application for managing Taverna workflows for the Apache Taverna Server.

## DashboardMainActivity.java
The DashbordMainActivity is the main activity of the application. This activity implements three fragments: `FavoriteFragment; NavigationDrawerFragment; WorkflowItemFragment`.
-	Sets a working directory to which the workflows will be persisted. This is done by defining a function `setUpWorkflowDirectory`. This function checks the state of the external storage i.e. mounted,  
```
if(Environment.getExternalStorageState().equals(Environment.MEDIA_MOUNTED)) {
   ...   
}
```   
then defines a new directory with default name APP_DIRECTORY_NAME for the workflows.
-	If the directory does not exists, we create one. If it cannot be created may be due to lack of external memory, we switch to internal memory. 
```
if (!workflowDirectory.exists()) {
    boolean state = workflowDirectory.mkdirs();
    if (state) {
        Toast.makeText(context, "Storage Ready", Toast.LENGTH_SHORT).show();
         Toast.makeText(context, "Home dir:" "+workflowDirectory.getAbsolutePath(),Toast.LENGTH_LONG).show();
     } else { //directory can't be created
      }
}
```  
-    But if the directory exits, we create the files as  
`sp.edit().putString(APP_DIRECTORY_NAME,workflowDirectory.getAbsolutePath()).commit();`  

-    The Dashboard main activity also defines the implementations for the navigation drawer `onNavigationDrawerItemSelected`.  

In the subsequent sections, we will be describing how the different fragments and navigation drawer are implemented to enable the functionalities to the application.

### The FavoriteFragment.java 
This class extends Fragment. It displays those workflows tagged as favorite from the list of workflows defined in the workflow fragment. it goes thus:  
-    Create an instance of the objects:  
+`myWorkflowDb` from the **Workflow_DB class**.  
+`favoriteAdapter` from the **FavoriteWorkflowAdapter**  
-    Create a new instance of this class as `fragment` for the given section number in  
```
public static FavoriteFragment newInstance(int sectionNumber) {
       ...
}
```  
-    When favorite fragment is displayed to the screen, `myWorkflowDb` gets those workflows described or identified as favorite in our workflow database. These have been assigned a **WORKFLOW_FAVORITE_KEY**.  
-    Every time the context menu is about to be shown, the function `onCreateContextMenu()` is called and is populated for the view. This menu presents 3 items: **select, comment and delete**.  
-    Whenever an item in a context menu is selected, the function `onContextItemSelected()` is called. The default implementation simply returns false to have the normal processing happen (calling the item's Runnable or sending a message to its Handler as appropriate). You can use this method for any items for which you would like to do processing without those other facilities.

### The NavigationDrawerFragment.java  

### The WorkflowItemFragment.java

## FlashScreenActivity.java
The SplashscreenActiviy extends the ActionBarActivity. It implements 4 functions: ` onCreate, onCreateOptionsMenu, onOptionsItemSelected and onResume`  
-	The **onResume** function calls the superclass as such: `super.onResume`, then setups initial application settings.
-	Checks if there is an active session and if so, directs to the DashboardMainActivity else requires login credentials i.e. directs to the loginActivity.

## SettingsActivity.java
This activity extends the PreferenceActivity and allows a user to set some custom settings on the application.
+ We declare a constant **ALWAYS_SIMPLE_PREFS** and initialise it to `false`. This constant determines whether to always show the simplified settings UI, where settings are presented in a single list.    
`private static final Boolean ALWAYS_SIMPLE_PREFS = false;`  
When set to ‘false’, settings are show as a master/detail two-pane view on tablets. But if set to ‘true’ a single pane is show on tablets.  
+ Some of the standard `PreferenceActivity` class functions implemented here are: `onPostCreate(), setupSimplePreferenceScreen(), onIsMultiPane(), isXLargeTablet(), isSimplePreferences(), onPreferenceChange(), bindPreferenceSummaryToValue()`.
+ `setupSimplePreferenceScreen()` shows the simplified settings UI if the device configuration dictates that a simplified, single-pane UI should be shown. It checks if the simplified preference is not set, returns  
```
if(!isSimplePreferences(this)){
     return;
}
```  
and adds general preferences. Binds the summaries of different preferences their values. When these values change, their summaries are updated to reflect the new values.  
```
addPreferencesFromResource(R.xml.pref_general);
bindPreferenceSummaryToValue(findPreference("pref_server_url"));
bindPreferenceSummaryToValue(findPreference("pref_player_url"))
```  
+ The `isXLargeTablet()` is a Helper method to determine if the device has an extra-large screen.   
+ The `isSimplePreferences()` method determines whether the simplified settings UI should be shown. This is true if this is forced via **ALWAYS_SIMPLE_PREFS**, or the device doesn't have newer APIs like `PreferenceFragment`, or the device doesn't have an extra-large screen. In these cases, a single-pane simplified settings UI should be shown.  
```
private static boolean isSimplePreferences(Context context) {
        return ALWAYS_SIMPLE_PREFS
               || Build.VERSION.SDK_INT < Build.VERSION_CODES.HONEYCOMB
               || !isXLargeTablet(context);
}

```  
+ Define a preference value change listener that updates the preference's summary to reflect its new value.  
```
private static Preference.OnPreferenceChangeListener sBindPreferenceSummaryToValueListener = new Preference.OnPreferenceChangeListener(){
	…
}
```  

+ The ``bindPreferenceSummaryToValue()` binds a preference's summary to its value. More specifically, when the preference's value is changed, its summary is updated to reflect the value. The summary is also immediately updated upon calling this method. The exact display format is dependent on the type of preference.

+ The class `GeneralPreferenceFragment` extends `PreferenceFragment`. It is a fragment that shows general preferences only. It is used when the activity is showing a two-pane settings UI. It is defined in the HONEYCOMB android version.

## WorkflowDetailActivity.java

### WorkflowAboutFragment  
This class extends the `Fragment` class. It uses the `WorkflowAboutFragment newInstance` factory method to create an instance of this fragment using some previously defined parameters: `mParam1` and `mParam2`. It returns A new instance of fragment WorkflowAboutFragment.
```
public static WorkflowAboutFragment newInstance(String param1, String param2) {
       WorkflowAboutFragment fragment = new WorkflowAboutFragment();
       Bundle args = new Bundle();
       args.putString(ARG_PARAM1, param1);
       args.putString(ARG_PARAM2, param2);
       fragment.setArguments(args);
       return fragment;
    }
```  

### WorkflowLicenceFragment  
This class implements same methods as the WorkflowAboutFragment. It implements the `onDetach()` function which is calle when the fragment is no longer attached to its activity that is after `onDestroy()`.  

### WorkflowRunHistoryFragment  


### WorkflowdetailFragment  


