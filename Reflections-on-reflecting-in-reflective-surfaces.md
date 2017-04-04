# Iteration 1
As a team we implemented a simple baseline piglatin translator. As we had previous experience with git it was not particularly difficult. Most tasks where easy some getting used to c++ again was required, as well as some reading up on google test framework to create the unit-tests.

No huge surprises.

Bertil: I have mainly used subversion as VCS and my previous experience actively using git was limited. The workflow with push and pull request after commit seems powerful but takes a while getting used to. When I joined the group, iteration 1 was already completed and a basic pig-translator from the command line was implemented. Hence, I acted like a test person using the download and build instructions and they worked fine.


# Iteration 2

Probably we could have merged more often, but due to the very small size of the project the only real issues where in the build scripts. These where fixed after accumulating some cruft due to the multiple people adding things.

Bertil: We assigned the various issues raised between us. We did some work sitting co-located but due to scheduling issues in the group most work was done sitting separately. This iteration we mostly worked on the master branch. To me the disadvantage of working separately was obvious. Some merge conflicts could actually have been avoided if knowing how others would restructure the code. Working with unit tests was useful and revealed some small bugs under development. I normally do these checks anyway but do not collect the tests and rerun them later on during development. 


# Iteration 3

Our code is well organized and nicely structured. Unfortunately we lack the time to implement some the asked for features such as image input.

Bertil: One issue that arose (that code review of course could not catch) was running the code on different platforms. One feature that was implemented was a GUI based translator. This was tested on one linux distribution but the dependencies required did not work on my machine (too old distro, ubuntu 14.04 as suggested in summer school for using ROS). For a "true" project/product, it must be decided on which platforms the code must be tested and run. Now it was solved by only providing the command line version if the dependencies are not available.
I believe the code is well structured but it lacks a coding convention on parameter names. Now we have the usual mixture between the two naming conventions exemplified by PigLatinTranslator and translate_word.  

# Iteration 4

Travis integration was not easy, but not completely trivial due to travis running some really old machines (ubuntu 12.04) while our project uses modern c++.

If a code review of another groups project is to be useful for both parties, it is essential that groups are in synch. This is really hard to accomplish in reality if you are not working full time on this. In our group we had paper deadlines and conference attendance the designated code review week in this course. Hence, suggested improvements from the code review got outdated.

Overall, we might have focused a bit too much on cool features for the translator than on the tool chain. 