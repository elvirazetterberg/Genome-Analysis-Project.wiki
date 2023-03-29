### Aim

The aim of this project is to use genetic sequence data to investigate the bacterium Enterococcus faecium and its genome, its gene expression profile in different mediums and what genes are essential for it to thrive and grow. E. faecium infects the blood of immunocompromized patients and thrives there despite the blood being a pretty poor medium. The bacterium is resistant to multiple antibiotics, which is why essential proliferation genes could be possible alternative targets during treatment.

Initially, reads sequenced with different machines will be used to assemble the genome of Enterococcus faecium which then will be evalutated and annotated. This genome will then be used as reference to compare gene expression levels in a rich BHI medium versus human serum. To investigate what genes are essential for growth, sequencing data when using transposon mutant libraries grown in BHI medium and human serum will be mapped to the genome. 

### Project plan
The project plan written in google sheets as a step-by-step list of steps to be performed to get results and analyze these results throughout the project. There are deadlines for each step. Internal deadlines are not definite, but more to stay on track. These deadlines are based on the predicted time (the Days column) I need to spend on each step. Hard, official deadlines are red.

I plan to spend about half a day after every analysis to write about the results and discuss these. This will also be time to clean up that section of my GitHub. This is marked in the project plan as "GITHUB" after every color block which represents an analysis section.

At the end of all analyses I will spend about 3 days looking through my results and discussions, and editing these ("Final touches" step). It will also be a time to clean up my GitHub. 

The expected input and output, as well as where the output will be placed in the directory structure, is also noted for each activity.

[Project plan](https://docs.google.com/spreadsheets/d/1OJlK8dmdIDMePKWjGDYVGfIK5C5nG5pfGeLAkfR9y0k/edit#gid=0)

### Timeline
The deadlines in the project plan are connected to a timeline sheet. This is more to give a visual overview of where in the project I'm expected to be and what steps in the project that need to be completed what day.

[Timeline](https://docs.google.com/spreadsheets/d/1OJlK8dmdIDMePKWjGDYVGfIK5C5nG5pfGeLAkfR9y0k/edit#gid=1654643796)

### Softwares

The softwares to be used are noted for each step in the project plan. A list of the softwares and their expected runtime is in the software sheet, linked below. Canu will take the most time, but this will give an opportunity to work ahead on things such as the Spades script or to write in GitHub.

[Software](https://docs.google.com/spreadsheets/d/1OJlK8dmdIDMePKWjGDYVGfIK5C5nG5pfGeLAkfR9y0k/edit#gid=1018140232)

### Data organization

The raw reads are stored as soft links which don't take up much data. However, after trimming the Illumina reads, the trimmed reads will be stored locally. The data will be organized in the following directory structure:

[Directory structure](https://docs.google.com/spreadsheets/d/1OJlK8dmdIDMePKWjGDYVGfIK5C5nG5pfGeLAkfR9y0k/edit#gid=1654518537)
