# Meeting #2 - 25 September 

Demo: http://tpetricek.github.io/wrattler/
 - At the moment, this lets you run some R code and pass data frames automatically from multiple cells (the service does not share state!) and also pass data to a JavaScript cell.
 - A lot more work is needed on better tracking of dependencies
 - The data should not be sent back and forth but put into a data store instead

Other notes about what's going on
 - We'll have a new person starting on October 16, so we should talk about AI assistants!
 - Charles has a student looking at visualization of deep classifiers 
    - Visualize how classifiers work - could this be used for "debugging classifiers"?
    - Would it be possible to use this for some nice mixed JS demos with images?

# Meeting #1 - 18 September

What is the scope of the project?

 - This is somewhere between spreadsheets and programming and both are useful sources of ideas
 - We are trying to add more spreadsheet-like experience to programming/data science scripting (i.e. rather than making spreadsheets more powerful, we want to make programming easier and more interactive and usable).

AI assistants to integrate 
 - We have datadiff already implemented, so this is an obvious candidate for integration
 - Another useful ones would be "preview with representative and outlier rows"

Where to start? What should we have for early demos? There are three nice themes in what we discussed:
 - _Refactoring of notebooks._ For example "distil the notebook and generate notebook with just code that is needed to get this visualization. This would be nice for exporting parts of a report into something that can be embedded in a third-party page (e.g. data journalism)
 - _Polyglot programming._ Make it possible to share data automagically between R and JavaScript (this is relatively easy to do and it is a nice use case to figure out the architecture).
 - _Datadiff integration._ A minimal version just generates one basic code block. A cooler version would be interactive visual editor that edits the DSL (as in TheGamma).

How to integrate this with Jupyter Notebooks?
 - Let's start with a minimal independent prototype so that we can get a better picture. Generally we can:
 - Server - can we use the existing Jupyter kernels to run our "logically stateless" services?
 - Client - could we embed the more interactive UI we want into Jupyter's UI?

Other assorted notes
 - "Literate data provenance" is a nice catchphrase for some of what we're doing here!
	