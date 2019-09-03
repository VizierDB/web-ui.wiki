This tutorial will get you started with Vizier by creating a simple demonstration notebook.  It assumes that you have [installed Vizier Desktop already](Desktop-Install).  

### First Steps

Launch Vizier from the command line 
```
$> vizier
```
Vizier usually takes a few seconds to start up.  Also, the first time you launch Vizier, it will take a minute or two to download supplemental files that it needs to run.  This will only happen the very first time you run it (and possibly after upgrades).  Eventually you should see something like the following printed out:
```
Vizier is up and running:
    - Access the Vizier ui in your browser at: 
 
    http://localhost:5000/vizier-db/api/v1/web-ui/vizier-db
```
Open the URL you see in your favorite web browser (Vizier gets tested on Chrome and Firefox, if you have problems with any other browser, [report it](https://github.com/VizierDB/web-ui/issues) so we can fix it).  If everything worked, you should see the following.

![](https://vizierdb.info/assets/screenshots/FreshProjectList.png)

**Click the (+)** to create a new project and **name it "Deer Ticks"**.  You should see a screen like the one below.

![](https://vizierdb.info/assets/screenshots/BlankProject.png)

Let's get acquainted with the Vizier interface.  In the upper left are several menus:
* **Projects** will let you rename the current project, switch to a different project, or export a project out of your copy of Vizier so someone else can import it into theirs.
* **Branches** lets you control Vizier's versioning system, going back to older versions of the notebook or creating parallel branches.  If you've used GIT, you should feel right at home.  If not, don't worry, we'll get back to this menu later in the tutorial.
* **Notebook** gets you back to the notebook view from anywhere.
* **Settings** lets you customize the notebook view.

There are also two menus that will appear later in the tutorial.  In the upper right you should see a message telling you that you're working on the Default branch.  The clock icon and link icon are shortcuts to branching functions in Vizier.  We'll get back to those in a bit.

### Loading a Dataset

Notebooks are made of cells, each of which is one step in a larger analytics workflow.  If you've used other notebooks like Jupyter, these should be familiar.  One major difference in Vizier is that there are many different types of cells or "modules", for you to choose from.  Go ahead and **click the (+) symbol** to create a new cell and **pick Load Dataset module**.  You should see a screen like this.




Notebooks are made of cells.  If you've used other notebooks like Jupyter, one of the main differences Vizier 


https://health.data.ny.gov/api/views/kibp-u2ip/rows.csv?accessType=DOWNLOAD
