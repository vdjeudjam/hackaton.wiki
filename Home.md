Welcome to the hackaton wiki!

This document gives a documentation of the functionalities of Taverna Mobile (application to control workflow of Apache Taverna Server).

# DashboardMainActivity.java
The DashbordMainActivity is the main activity of the application. This activity implements three fragments: `FavoriteFragment; NavigationDrawerFragment; WorkflowItemFragment`.  
## The FavoriteFragment.java 
This class extends Fragment to display those workflows tagged as favorite from the list of workflows defined in the workflow fragment. it goes thus:  
1. Create an instance of the objects:  
+`myWorkflowDb` from the **Workflow_DB class**.  
+`favoriteAdapter` from the **FavoriteWorkflowAdapter**  
2. Create a new instance of this class as `fragment` for the given section number in `public static FavoriteFragment newInstance(int sectionNumber) {...}`.  
3. When favorite fragment is displayed to the screen, `myWorkflowDb` gets those workflows described or identified as favorite in our workflow database. These have been assigned a *WORKFLOW_FAVORITE_KEY.  
4. Every time the context menu is about to be shown, the function `onCreateContextMenu()` is called and is populated for the view. This menu presents 3 items: **select, commenting and delete**.  
5. Whenever an item in a context menu is selected, the function `onContextItemSelected()` is called. The default implementation simply returns false to have the normal processing happen (calling the item's Runnable or sending a message to its Handler as appropriate). You can use this method for any items for which you would like to do processing without those other facilities.

We define a function setUpWorkflow which creates a location for a `workflow` event if it does not exist.  
It also defines the implementations for the navigation drawer `onNavigationDrawerItemSelected`. This has six navigation items

# RunResult.java

# SettingsActivity.java

# WorkflowDetailActivity.java