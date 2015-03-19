#1.5 to 1.6 Upgrade

##Step 1:
Create a new uFrameProject, in the same folder as your old project file, right-click on the folder and select uFrame->New Project.

##Step 2:
Now you need to convert your graph files, select each graph file and choose "Upgrade Format" in the inspector.  This will create a new file 
called "{OldName}-New".

##Step 3:
Click on your project to view it in the inspector. Now add the newly created diagram file to the project by selection the '+' button next to 
project diagrams.

##Step 4:
At this point you should be able to select your project in the uFrame designer.  If there are any project issues ("Noted in the project inspector") you will need to correct them as specified.

##Step 5:
Once the issues have been corrected. Save & Compile your diagram.

#Code Updates
## ViewModel base classes
ViewModels: All Editable ViewModel files need to explicitly derive from its base.  1.5 Editable ViewModels look like this
public partial class MyViewModel {

}
It should look like this
public partial class MyViewModel : MyViewModelBase {

}

