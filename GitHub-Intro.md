> [!CAUTION] 
> Documentation in progress—this page may change!

# Welcome
So this is the IEEE Robotics Wiki you've been hearing about. <br>What can you find here? 
* A **GitHub Crash Course**
  * Collaboration on GitHub *is not* like G Suite or Office365; there is a small (but rewarding) learning curve
  * If you're new to git and GitHub, we have plenty of resources to get you started!
* **Software Instructions**
  * We have guides on how to install and configure the software we use (like the Arduino IDE, VSCode, PlatformIO, KiCAD, and Solidworks)
  * Even if you already have these installed, it's important to configure your software to match our needs. We have listings of specific addons, libraries, packages, and settings you'll need in order to work work with us effectively
* **Standards Guide**
  * Building our bot each year involves three subteams and dozens of smaller projects and tasks within each subteam
  * Keeping all of that organized is vital, so we made this guide to help everyone stay on the same page
  * It contains guidelines and examples of how to format your work (in all our various apps) so that it matches our team's needs.
* **Process Documentation** 
  * We have several guides for common processes like programming microcontrollers, milling PCBs in the ECE Makerspace, and using our 3D printers
* **Templates** 
  * To speed things up, we provide several different templates and boilerplate documentation that you can copy and use as needed


<br><br><br>
<!-- White space between next major section -->


# What is GitHub?
GitHub is a collaborative platform that projects, teams, and even large corporations use to organize their work. It primarily hosts repositories, which are like single projects; they usually contain code or other relevant files, and can also feature readmes or wiki pages (like the one you're on now). 

## What is Git?
Git is at the core of GitHub. From [Wikipedia](https://en.wikipedia.org/wiki/Git):
> Git is a [distributed version control](https://en.wikipedia.org/wiki/Distributed_version_control) system that tracks versions of files. It is often used to control source code by programmers collaboratively developing software.

What if you and your teammate are both working on the same code for a programming project? How do you combine the lines of code you wrote with theirs? Instead of manually overwriting files or copy-pasting all day, Git can merge the changes for you, warn you about conflicts, help you compare differences, and so much more!

## NCSU GitHub Accounts and IEEE Robotics
If you've taken [E 115](https://e115.engr.ncsu.edu/introduction-to-xhtml/github-account-preparation/), you probably remember setting up a GitHub account to host your webpage project for the course. You did this on the [NCSU GitHub Enterprise](https://it.engr.ncsu.edu/services/github/) instance, a special version of GitHub that is internal to NC State. <br>
Unfortunately, you won't be able to use that same account to contribute to our GitHub organization; we do not use GitHub Enterprise.

**If you don't have one already, you'll need to make a non-enterprise GitHub account at https://github.com/signup**

GitHub does offer free benefits for students through [GitHub Education](https://github.com/education/students), including access to Coplilot (a generative AI coding companion). You can access these benefits via their [student application page](https://education.github.com/discount_requests/).

## Crash Course
If you've never used git or GitHub before, **we strongly recommend watching this video** to learn the basics. 
In exchange for 45 minutes of your time, you'll be learning a highly valuable skill that engineers and programmers use every day. *You don't need to follow along with their examples unless you want to!*

[![YouTube video thumbnail](https://img.youtube.com/vi/tRZGeaHPoaw/0.jpg)](https://www.youtube.com/watch?v=tRZGeaHPoaw)

## Git Terminals Vs GUIs
If you prefer using a graphical interface (many people do!) instead of typing git commands, you can consider installing [GitHub Desktop](https://github.com/apps/desktop). With it, you can manage your local file copies and git repositories in a GUI with seamless GitHub integration. <br>
Here's a short [tutorial video about GitHub Desktop](https://www.youtube.com/watch?v=8Dd7KRpKeaE)

If you'll be sticking to a terminal and using git commands, understanding the commands is important. 
The [W3Schools Git Tutorial](https://www.w3schools.com/git/) is a good reference (and don't forget about the [`git help`](https://git-scm.com/docs/git-help) command).

Some of the software we use (like VSCode) integrates git in its own user interface to make syncing your work with GitHub easy. You'll find details about this on each software's wiki page. 

## Markdown
The text on each GitHub wiki and in each readme.md file uses markdown formatting to add headings, bold, italics, links, and other things. As you're writing documentation, we strongly recommend you familiarize yourself with the [GitHub markdown reference](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax)

<br><br><br>
<!-- White space between next major section -->


# Navigating our GitHub Organization
TODO: Org overview

## Core Projects / Repositories

### .github and .github-private
When you visit our GitHub organization's [Overview page](https://github.com/NCSU-IEEE-Robotics) you'll be greeted by a big block of information, and above it you'll see *readme.md* in small text. This is called an [organization profile](https://docs.github.com/en/organizations/collaborating-with-groups-in-organizations/customizing-your-organizations-profile#organization-profile-readmes), and it's really just a readme file that's located in the [.github](https://github.com/NCSU-IEEE-Robotics/.github) and [.github-private](https://github.com/NCSU-IEEE-Robotics/.github-private) repositories for the organization. *Fun fact: you can create a readme.md [for your own GitHub profile](https://docs.github.com/en/account-and-profile/setting-up-and-managing-your-github-profile/customizing-your-profile/managing-your-profile-readme) as well*

Our organization has two separate profile readmes. One is public, and is what people that aren't in our organization, or aren't logged into GitHub will see. That one is stored in the profile folder within the .github repo. The other is private, located in .github-private, and is visible by default when our members view the organization.


### Wiki (You are here)
TODO: Wiki Project (changes, roadmap, progress tracker)
TODO: Issues on the wiki repo for suggesting changes / updates / new content


<br><br><br>
<!-- White space between next major section -->


# Teams
TODO: Organization-wide repos and projects vs Team ones: where to store your work

## Electrical
TODO
## Hardware
TODO
## Software
TODO



___
**Page last updated:** August, 2024