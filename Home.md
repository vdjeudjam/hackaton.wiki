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
if(!workflowDirectory.exists()) {
   boolean state = workflowDirectory.mkdirs();
   if(state){
      Toast.makeText(context, "Storage Ready", Toast.LENGTH_SHORT).show();
      Toast.makeText(context, "Home dir: "+workflowDirectory.getAbsolutePath(),Toast.LENGTH_LONG).show();
     }else { //directory can't be created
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
This class defines a Fragment used for managing the interactions and presentation of the navigation drawer. It thus extends the `Fragment` class.  
+    define a constant String type **STATE_SELECTED_POSITION** to keep the position of an item selected.  
+    define a shared preference, **PREF_USER_LEARNED_DRAWER** that tracks whether a user has manually expanded the drawer.
+    define a helper component **mDrawerToggle** of type **ActionBarDrawerToggle** that will tie the action bar to the navigation drawer.  
+    also define a pointer **mCallbacks** that points to the current callbacks instance in the Activity.  
+    Override (redefine) the `onCreat()` function to, read in the flag indicating whether or not the user has demonstrated awareness of the drawer.  
```
   mUserLearnedDrawer = sp.getBoolean(PREF_USER_LEARNED_DRAWER, true);

   if (savedInstanceState != null) {
      mCurrentSelectedPosition = savedInstanceState.getInt(STATE_SELECTED_POSITION);
      mFromSavedInstanceState = true;
   }
```  
Then select either the default item (0) or the last selected item.  
`selectItem(mCurrentSelectedPosition);`  
+    The `onActivityCreated()` function, pas a **TRUE** boolean value to `setHasOptionsMenu()` indicating that this fragment would like to influence the set of actions in the action bar.
+    `onCreateView()` creates and returns the view hierarchy associated with the fragment. It inflates the navigation drawer with list items.    
+    `setUp()` users of this fragment must call this method to set up the navigation drawer interactions. It sets a custom shadow that overlays the main content when the drawer opens  
        `mDrawerLayout.setDrawerShadow(R.drawable.drawer_shadow, GravityCompat.START);`
Then the `ActionBarDrawerToggle` ties together the proper interactions between the navigation drawer and the action bar app icon.
```
    mDrawerToggle = new ActionBarDrawerToggle(
           getActivity(),                    
           mDrawerLayout,                    
           R.drawable.ic_drawer,             
           R.string.navigation_drawer_open,  
           R.string.navigation_drawer_close)
```
It overrides two methods: `onDrawerClosed()` and `onDrawerOpened()`.
If the user hasn't 'learned' about the drawer, open it to introduce them to the drawer, as per the navigation drawer design guidelines.  
```
    if (!mUserLearnedDrawer && !mFromSavedInstanceState) {
            mDrawerLayout.openDrawer(mFragmentContainerView);
        }
```  
Defer code dependent on restoration of previous instance state.
        mDrawerLayout.post(new Runnable() {
            @Override
            public void run() {
                mDrawerToggle.syncState();
            }
        });

+    `onAttached()` is a lifecycle Callback where the fragment ensures that the host activity implements the communication interface declared by the fragment activity within which the fragment is managed.  
```
public void onAttach(Activity activity) {
        super.onAttach(activity);
        try {
            mCallbacks = (NavigationDrawerCallbacks) activity;
        } catch (ClassCastException e) {
            throw new ClassCastException("Activity must implement NavigationDrawerCallbacks.");
        }
    }
```  
+    The `onConfigurationChanged()` function is used to forward the new configuration to the drawer toggle component earlier defined as *mDrawerToggle. `mDrawerToggle.onConfigurationChanged(newConfig);`  
+    In the `onCreateOptionsMenu` function, the function `showGlobalContextActionBar`, is used to control the top-left area of the action bar.  
```
    if (isDrawerOpen())
       showGlobalContextActionBar();
       super.onCreateOptionsMenu(menu, inflater);
    }
```  
+    The `showGlobalContextActionBar` function as defined by the navigation drawer design guidelines, updates the action bar to show the global app 'context', rather than just what's in the current screen.
+    `NavigationDrawerCallbacks` is a callbacks interface that all activities using this fragment must implement. It is called when an item in the navigation drawer is selected.  

## FlashScreenActivity.java
The SplashscreenActiviy extends the ActionBarActivity. It implements 4 functions: ` onCreate, onCreateOptionsMenu, onOptionsItemSelected and onResume`  
-	The `onResume()` function calls the superclass as such: `super.onResume`, then setups initial application settings.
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
+  This class implements the `ActionBarActivity`. It implements four fragments: `WorkflowAboutFragment, WorkflowLicenceFragment, WorkflowRunHistoryFragment, WorkflowdetailFragment`.  
+  defines the class `SectionsPagerAdapter` that returns a fragment corresponding to one of the sections/tabs/pages.
```
public class SectionsPagerAdapter extends FragmentPagerAdapter {

        public SectionsPagerAdapter(FragmentManager fm) {
            super(fm);
        }
```  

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

### WorkflowLicenceFragment.java  
This class implements same methods as the WorkflowAboutFragment. It implements the `onDetach()` function which is called when the fragment is no longer attached to its activity that is after `onDestroy()`.  

### WorkflowRunHistoryFragment  
This class uses the newInstance() factory method to create an instance of this fragment using some provided parameters. It thus returns a new instance of fragment WorkflowRunHistoryFragment.

### WorkflowdetailFragment.java  
It defines and presents every detail information about a workflow.
+ It uses the factory method `newInstance()` to create and return a new instance of this fragment for a given section number.  
+  the class `public static void setWorkflowDetails(final Workflow wk){ ... }` presents every detail about a given workflow.
+  the function createTextView() creates and returns a new TextView
```
    public TextView createTextView(Context mcontext, String placeholder){
        ...
    }
```
+ define a function createEdiText() to create and return a new EdiText view
```
    public EditText createEditText(Context ctx, int i){
        ...
    }
```  
+  Define a class `private class WorkflowRunTask extends AsyncTask<String, Void, String>{ ... }` which fetches and computes the framework on which the run inputs are to be built and entered.
+  We define a class `WorkflowProcessTask` which sends request for the execution of a run on a Taverna server through the Taverna player using the Player API. This process passes through several steps as:  
    1. Downloading and caching a local version of the workflow whose run we need.  
    2. uploading the workflow through the portal to register it so a run can be generated from it. The request requires some authentication.  
    3. Retrieving the results and extracting data required to create a run (the workflow_id) as provided by the results.  
    4. Posting a run request to the player so that a new run can be created and started.  
    5. retrieving a run framework so that users can know what types of input is expected for a successful run
    6. retrieving and displaying run results.  
+  The function onPostExecute() receives a result from the player as a json describing the workflow that has just been uploaded along with key components that can be used to generate a run from thw workflow. A run is started that would fetch and build a sample UI for a workflow run to be executed the json result that describes the uploaded workflow.  
```
protected void onPostExecute(String s) {
            progressDialog.dismiss();
            System.out.println(s);
            s = s.substring(1, s.length());
            try {
                JSONObject workflowJson = new JSONObject(s);
                new WorkflowRunTask(getActivity()).execute(workflowJson.getString("id"));

            } catch (JSONException e) {
                e.printStackTrace();
            }

        }
```
+  The class `private class WorkflowDriveUpload extends  AsyncTask<String, Void, String>{ ... }` uploads workflows from myexperiment to DropBox.  














