# Information Plan

> The Information Plan ... is the primary document you will use to plan how to manage the publications project, providing the basis for your preliminary estimates of the schedule and budget needed to complete the project.

## Goals and Objectives of the Development Project
- [ ] Build a blog/knowledge and discussion portal which meets a modern tech stack criteria 
- [ ] Topic-based
- [ ] Easy to comprehend, accessible, and logically structured WebUI
- [ ] Categories and tags
- [ ] Contributable to by the community
- [ ] Based on Github PR/issues system for revision and correction
- [ ] Should provide context-based search as well as analytics data to help aid in the decision-making priorities for written topics


## Goals and Objectives for the Publications
- [ ] Many output formats for appealing to a wider audience (PDF, HTML both Single and Chunked, EPUB/Mobi and possibly DocBook XML for machines.)
- [ ] Continuous Integration via TravisCI (Various formats are built and updated automatically after new PR's have been merged)

## Preliminary User Profile    
- [ ] Everyone layman and scholar alike.    
- [ ] No knowledge is assumed, and an attempt is made to provide background information on each subject    
- [ ] [Every Page is Page One](https://everypageispageone.com/)    

## High-Level Task Analysis    
- [X] ~~Setup Github Repository master and GH-pages branches~~    
- [X] ~~Prepare Readme and Wiki~~  
- [X] ~~Create Initial Jekyll build and framework~~
- [ ] Shape the basic(following the KISS principle) Jekyll page theme and YAML data structures
- [ ] Build logic for PR contribution system/GitHub via Editme link
- [ ] Document build steps for various outputs, the steps needed and tools required (asciidoctor, daps, Ruby, etc.)
- [ ] Plan TravisCI integration, build scripts and automation
- [ ] Prepare several test posts
- [ ] Implement context-based search via Algolia (Containers in page for displaying real-time search results from Algolia DB)
- [ ] Test context-based search system - finalize topic weights
- [ ] Create a few categories and tags (Think this topic though, changing it can affect analytics)
- [ ] Research commenting system    
- [ ] A way to filter and moderate spam / unhelpful comments    
- [ ] Implement commenting system    
- [ ] A document of rights, that ensures the mutual respect of all persons involved
- [ ] Contributors agree when using the site to adhere to these rules of mutual respect. If at any time a contributor breaks the rules there will be a consequence (To be decided at a later time)   
- [ ] Avoiding Plagiarism - The Moral Scholar - by Jcayouette     
- [ ] Citing Your Sources - The Moral Scholar - by Jcayouette    
- [ ] Debate with Respect - The Moral Scholar - by Jcayouette    
- [ ] The Right of Free Speech within a Moral Framework by Jcayouette
- [ ] Avoiding Logical Fallacies - The Moral Scholar - by Jcayouette  

  
## Design Implications and Publications Strategy
- [ ] Combination of Github Pages and Jekyll + the asciidoctor-plugin
- [ ] Continuous Integration via TravisCI on PR acceptance - Includes fresh builds of documents as PDF, HTML or Epub/Mobi
- [ ] Implement Algolia search, docsearch.js and indexing
- [ ] Implement a commenting system
- [ ] Prepare an ethics/morality system for contributors to respect and adhere too.

## Preliminary Media Selection
- [ ] The first article will be entitled "The Tyranny of Tolerance" This is an excellent starting point for engagement.

# Project Plan

> The Project Plan takes the creative ideas of the Information Plan and sets a course for their development ... A Project Plan that carefully specifies what can be built in the allotted time and at the designated level of quality removes some of the risks.

## Estimate of Scope and Complexity
- [ ] The scope is vast and therefore this will remain an epic
- [ ] Complexity is quite high requiring knowledge of many modern tech stacks, Linux command line use, various programming languages (Ruby, javascript) static site generators, markup and stylesheet languages, github, CI, and web development process and methods 

## Estimate of Time and Budget
- [ ] Generally will be written in evening, occasionally during a required context switch at work. (Many concepts researched and implemented here will find their way into my enterprise/open source projects)
- [ ] No monetary funding required at present (Just goodwill and lots of elbow grease)

## Estimate of Required Resources
- [ ] Everything is stored on Github - no special equipment required
- [ ] A simple computer system(s) for coding (Desktop/Laptop)
- [ ] Glasses for Reading, reading, and more reading
- [ ] Time

## Milestone Schedule
- [ ] Currently as time permits with family / work

## Roles of Responsibilities of Team Members
- [ ] Currently only me :) Everything

## Production Plan
- [ ] Weekly posts that are well researched and defined. 
## Localisation & Translation Plan
- [ ] Currently will only be offered in English - In the future localization would be more than welcome but I would need to onboard or outsource to translators

## Testing Plan
Monthly log checks on TravisCI to ensure the process is error-free

## Maintenance Plan
Maintaining docs are a huge process, this will be shaped once we have a working system in place. Generally, docs as the code will be adopted (review, pull/fork, modify, push/PR, review, merge). 