# Project Assignments Overview 

The point of the Project Assignments is to try out the skills you've learned in the course on your own dataset. The goal is ambitions because we want you to try to examine your dataset and ***learn something new***. Something new that you've learned is also called a "research finding". This means that you can write a scientific paper about it. (You may be thinking. What!? What? That's too much!! But not to worry, we will guide you. More on this below.

The point is simply that we've been working on understanding networks and natural language processing, so the idea is to find a dataset to analyze that will let you show off that you can use these tools to learn about the world. 

Here are some example datasets that it might be fun to work with. 

* Specialized wikis for whatever you're into. E.g. 
   * [Wookiepedia](http://starwars.wikia.com/wiki/Main_Page)
   * [Game of Thrones Wiki](http://gameofthrones.wikia.com/wiki/Game_of_Thrones_Wiki)
   * [Simpson's Wiki](http://simpsons.wikia.com/wiki/Simpsons_Wiki) or one of the other Simpson's wikis.
   * [Bruce base](http://brucebase.wikidot.com/.)
   * Etc, etc.
* IMDb (networks of movies connected by actors), reviews of movies, movie durations, etc. For movie-datasets, also check out https://grouplens.org/datasets/movielens/latest/
* [Wikileaks](https://wikileaks.org/index.en.html)
* [Twitter](https://twitter.com)
* More examples can be found in [Jim Bagrow's list](http://bagrow.com/dsv/datasets.html)
* And _new ideas for datasets are very welcome_. You should work with something that interests you - that way the project will be much more fun to work on.

**Combining datasets is encouraged to learn new things** (e.g. how the weather impacts network structures or something)

You will be working together in groups just as for the first two assignments.

## Project Assignment A 

The first part of the final project is **a 2 minute movie**, which should explain the central idea/concept that you will investigate in your final project. You're making the movie so that the TAs and I can give you feedback, and so that other groups can 'steal' your ideas (and you can steal ideas from them). The movie must contain the following

* An explanation of the central idea behind your final project (what is the idea?, why is it interesting? which datasets did you need to explore the idea?, how did you download them)
* An outline on the elements you'll need to get to your goal & the implementation plan..  
* A walk-through of your preliminary data-analysis, addressing
  - What is the total size of your data? (MB, number of rows, number of variables, etc)
  - What is the network you will be analyzing? (number of nodes? number of links?, degree distributions, what are node attributes?, etc.)
  - What is the text you will be analyzing?
  - How will you tie networks and text together in your paper?

But other than that, there are no constraints on the video format. And we do appreciate funny/inventive/beautiful movies, although the academic content is most important. Note that we'll display the movie to the entire class.

> Handing in the assignment: Simply upload your video to [youtube](http://youtube.com/) (the higher the resolution the better) and submit the link to [peergrade](http://peergrade.io/).
> 

## Project Assignment B

Ok. So a paper and a finding. What's that about. What I'm trying to do is to push you to go beyond simply running the analyses we did on the superheros and actually use your skills to do some science. By asking you to present a finding, what I want is for you to think carefully about the results of your analyses. What is it that you find?

It doesn't have to be something super fancy. Maybe your finding is just that the houses in Game of Thrones don't align with the communities in the networks. Then think about why that's the case given what you know about the show, and run further analyses to support and expand your theories. Or you find that the most important character in the Simpson's is Moe the bartender, then you confirm using additional centrality measures and investigate if this changes over time in the episodes. And when change-points happen. Etc. Perhaps you have a hypothesis that you'd like to disprove. You can of course also be much more ambitious - I'm giving these examples to provide a sense that it's perhaps not so hard.

The deliverables for Project Assignment B are.

* **A Paper**. The paper should contain your analysis, it should tell the story about the data that you're interested in getting across. 
* **An Explainer Notebook**. The Notebook should contain all the behind the scenes stuff, You should link to the notebook from the paper (in the *Methods* section). 

## More about the paper

Click on the link below to hear me talk about the elements of scientific papers. What to put in this one

[![link to video](https://img.youtube.com/vi/vtppZ3wDVGs/0.jpg)](https://www.youtube.com/watch?v=vtppZ3wDVGs)

The paper should have all the elements that are in the templates (links below): Abstract, Significance Statement, Introduction, Results, Discussion. In the video I talk about tips & tricks that will bring success.

**BUT YOU ONLY HAVE  MAX 5 PAGES** (incl references) and max 5 figures. Less/shorter is OK, longer is not OK.

Link to templates here
* [Article template (overleaf)](https://www.overleaf.com/latex/templates/template-for-preparing-your-research-report-submission-to-pnas-using-overleaf/fzcbzjvpvnxn)
* [Article template (MS Word)](https://www.pnas.org/pb-assets/authors/PNASTemplateforMainManuscript-1645821915200.docx)

## More on the explainer notebook

The notebook should contain your analysis and code. Please structure it into the following 4 sections

1. Motivation 
  - What is your dataset? 
  - Why did you choose this/these particular dataset(s)? 
  - What was your goal for the end user's experience? 
2. Basic stats. Let's understand the dataset better
  - Write about your choices in data cleaning and preprocessing
  - Write a short section that discusses the dataset stats (here you can recycle the work you did for Project Assignment A)
3. Tools, theory and analysis. Describe the process of theory to insight 
  - Talk about how you've worked with text, including regular expressions, unicode, etc.
  - Describe which network science tools and data analysis strategies you've used, how those network science measures work, and why the tools you've chosen are right for the problem you're solving. 
  - How did you use the tools to understand your dataset?
4. Discussion. Think critically about your creation 
  - What went well?, 
  - What is still missing? What could be improved?, Why? 

5. Contributions. Who did what?

  - You should write (just briefly) which group member was the main responsible for which elements of the assignment. (I want you guys to understand every part of the assignment, but usually there is someone who took lead role on certain portions of the work. That’s what you should explain).

  - It is **not** OK simply to write "All group members contributed equally".

#### Some additional notes:
Make sure that you use references when they're needed and follow academic standards.

I **envision *Part 3: Tools, theory and analysis* as the central part of the assignment**, where you basically go through the steps in the analysis. So the structure of this part would be something like

* Explain the overall idea
* Analysis step 1
   1. explain what you're interested in
   2. explain the tool
   3. apply the tool
   4. discuss the outcome
* Analysis step 2
   1. explain what you're interested in
   2. explain the tool
   3. apply the tool
   4. discuss the outcome
* Analysis step 3, 
   - ... and so on until the analysis is done

