# To do list: 

## Introduction  

### done
* Needs an introduction page (which can be extracted from the [pre course information](http://trim/HPRMWebClientClassic/?uri=3570167&t=record&lang=ln_english&mbd=false)) covering learning outcomes, who it is aimed at and summary of content.  
* Mention that it is aimed at Natural England advisers and specialists, and includes relevant examples.
* Does not run in Internet Explorer 11 so you should use Chrome Browser. (Does it work in R Studio?).
* It’s also worth recommending to watch the video first providing an overview of R and RStudio.
* How to use this tutorial.  Looks good.

## SESSION 1: Data Types.  

### done
* Maybe include a screenshot of a table with some data in it.
* Vector:  What are vectors.  Explain that vectors are a list of values that must all be of the same type and can contain numeric, text, logical or categorical data.
* Have specific section of numeric vectors covering : operator, rep and seq functions.
* Need to introduce the concatenate function ‘c’ and maybe have code examples of assigning and viewing variables.
* Similarly have separate sections introducing character, logical and factors types, with an example of when they might be used
* Have questions to test knowledge after concepts have been introduced.
* Matrix:  Need to introduce arguments to matrix function before question, but otherwise good.
* Data frame.  What is a data frame?  Add that when you import data from Excel etc. it will be stored as a data frame.  Unlike a data frame each column can contain different types of data.  
* Assignment operator should be introduced under vectors.
* Recap calling objects:  Title and instructions need to be clearer.  ‘You can see the see value of an object by….’.  Include worked example with output before asking user to try themselves.
* Accessing data in data frames. Include worked example for each indexing method.  Also, it’s quite a lot of information to take in in one go.  Maybe needs its own page.  Only show ‘all the data’ and ‘single columns’ then click ‘Continue’ for Index referencing.  Need to be clear of the difference of using $ (which returns a vector) and referencing by name (which returns a data frame).  
* Missing values.  Explain when you might have a missing value.

## Session 2.  
### done
* Importing data.  Maybe have this session after functions.  
* Give an example of when you would import data, e.g. data from surveyed entered into Excel.  Need to explain the format that the data should be in, i.e. single row with header information.  Data in columns.  No summary columns/rows.
* The working directory.  At the pilot R training I was asked why forward slashes / double backslashes (and I wasn’t able to give an easy explanation!).
* Importing csv.  Show what example data looks like when imported into R.
* Importing other formats.  It should be possible to install extensions for Excel now.  Good opportunity to introduce extensions and provide an example.
* RStudio’s global environment. Rename ‘Importing data in R Studio?’  Pictures missing.
* Exercise. Is it possible to get this to work as an exercise with data already loaded to shinyapps?  

## Session 3. Functions.  
### to do
* Operations on R objects.  May ‘As well as using mathematical operators on individual numbers, you can also use them to manipulate whole vectors, matrices and data frames. 
>**CK: I don't understand, that's what it says isn't it?**
* Exercise: birds. We’re testing on functions (sum) that they’ve not seen before. 
>**CK: I think its self explanatory enough, and also the instructions are to run each line, so they will learn one way or another.**

### done
* How do functions work.  Probably need to explain what functions are, not sure ‘make R do something else’ really helps!  
* Components of a function pictures missing.
* How to find help.  Claire Pinches asked for a list of functions.  I’m not sure that listing all the functions in base R really helps.  Maybe provide a list of some of the key functions in groups and allow users to explore the help.  Is there an external list of functions we can also link to?  Maybe move this section to the end of the functions session.
* Mathematical operators.  All good.
* Example: Water table.  Maybe covert from centimetres to metres after subtracting two years.
*  (water.table.rpt - water.table)/100 
* Logical operators. All good.
* Relational operators.  For the exercise need to first introduce comparing two vectors.

## Summary statistics.  
### to do
* Start with how to calculate mean, median and mode and explain difference (and types of data). ** CK: isn't that what I do?  Maybe this is from earlier version. **

### done
Random numbers.  Introduce when you would want to use random numbers, particularly for the different distributions.

## Graphs. 
### to do
* I’m not sure the plot(birds) example is helpful.  Need examples for different types of graphs.
* Need introduction to statistical tests.  (See GSS R training).

### done