# Iteration 1
As a team we implemented a simple baseline piglatin translator. As we had previous experience with git it was not particularly difficult. Most tasks where easy some getting used to c++ again was required, as well as some reading up on google test framework to create the unit-tests.

**Gustav** I have used GIT in all projects since sometime before 2010, so this was not particularly new to me. Using push and pull requests requires some more discipline than we perhaps had but it worked out ok anyway since we are not a particularly large group. We setup a basic translator before Bertil joined the group, that we then extended in future iterations.

**Bertil:** I have mainly used subversion as VCS and my previous experience actively using git was limited. The workflow with push and pull request after commit seems powerful but takes a while getting used to. When I joined the group, iteration 1 was already completed and a basic pig-translator from the command line was implemented. Hence, I acted like a test person using the download and build instructions and they worked fine.

**Mattias:** I have used GIT before in several projects. What I have not done before is to have to consider and deal with the whole build chain, since this has usually been taken care of by other people. While I was not the main person setting it up this time either, I got some additional insight into the process of doing it and feel more confident in being able to do it on my own in the future. Three out of the four people in the team meet early in the project and during this time we put together most of the foundations of the code base. 

# Iteration 2

Probably we could have merged more often, but due to the very small size of the project the only real issues where in the build scripts. These where fixed after accumulating some cruft due to the multiple people adding things.

**Gustav** We assigned various tasks to one another, working together at first and later separately. In previous projects i had not really used any standardized testing frameworks, but this proved to be quite easy and convenient here so will probably do more of it in the future. Not having a real plan for the design and architecture made the process somewhat chaotic at times, but since git is quite good at fixing merges it worked out in the end.

**Bertil:** We assigned the various issues raised between us. We did some work sitting co-located but due to scheduling issues in the group most work was done sitting separately. This iteration we mostly worked on the master branch. To me the disadvantage of working separately was obvious. Some merge conflicts could actually have been avoided if knowing how others would restructure the code. Working with unit tests was useful and revealed some small bugs under development. I normally do these checks anyway but do not collect the tests and rerun them later on during development. 

**Mattias:** I have previously not written tests using a standardized testing framework and it was simpler than I would have imagined (after the dependencies were put in place). The test suite helped us make sure that most of the code did not break silently. The test framework could however not be used to test the command line interface of the program. Large restructuring of the code was made in order to get all the functionality behind the same command line interface. Problems in the work flow and merge conflicts arising due to this restructuring could have been avoided by better communications and architectural plans and documents of the software.

# Iteration 3

Our code is well organized and nicely structured. Unfortunately we lack the time to implement some the asked for features such as image input.

**Gustav** Initially we had some issues with running the system on different operating systems, but this was resolved ones the issues where identified. (by disabling some parts when dependencies where missing). Since the actual translation code was shared between the gui and command line interfaces this was not really a big issue. If someone other than Mattias would have wanted to extend the gui it might have required some more work to make it run, perhaps by bundling the dependencies.

**Bertil:** One issue that arose (that code review of course could not catch) was running the code on different platforms. One feature that was implemented was a GUI based translator. This was tested on one linux distribution but the dependencies required did not work on my machine (too old distro, ubuntu 14.04 as suggested in summer school for using ROS). For a "true" project/product, it must be decided on which platforms the code must be tested and run. Now it was solved by only providing the command line version if the dependencies are not available.
I believe the code is well structured but it lacks a coding convention on parameter names. Now we have the usual mixture between the two naming conventions exemplified by PigLatinTranslator and translate_word.  

**Mattias:** When I added the graphical user interface I thought I had covered the relevant aspects needed for everyone to be able to build the program. The packages needed are searched for in the CMAKE file and if they are missing there will be an error telling the developer what is wrong. The checks I wrote was unfortunately insufficient due to minor version differences in the libraries available to Ubuntu 14.04 compared to Ubuntu 16.04. After discovering that this was an issue it was solved rapidly, with the GUI feature omitted if the required dependencies are not accessible. I think it is better to get some warnings and a working product with less features if built in an environment missing dependencies for certain features. I am quite satisfied with the result.

# Iteration 4

Travis integration was not easy, but not completely trivial due to travis running some really old machines (ubuntu 12.04) while our project uses modern c++.

If a code review of another groups project is to be useful for both parties, it is essential that groups are in sync. This is really hard to accomplish in reality if you are not working full time on this. In our group we had paper deadlines and conference attendance the designated code review week in this course. Hence, suggested improvements from the code review got outdated.

Overall, we might have focused a bit too much on cool features for the translator than on the tool chain. It made the task more fun though!