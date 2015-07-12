Welcome to the hackaton wiki!

This wiki gives a documentation of the functionalities of Taverna Mobile. Taverna Mobile is an android based application for managing Taverna workflows for the Apache Taverna Server.

# DashboardMainActivity.java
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

## The FavoriteFragment.java 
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

# RunResult.java

# FlashScreenActivity.java

# SettingsActivity.java

# WorkflowDetailActivity.java