# Independent Study in Text Analytics

## Description

The analysis of texts can be a daunting prospect, whether it is millions of small texts posted as messages or thousands of large texts made up of thousands of words. Texts are messy, the product of humans who have more than one way to apprehend the world — and usually apprehend it quite differently — who are, in fact, negotiating reality via texts. However messy they appear, texts produce results predictably and are more structured than they might appear. Of the many dimensions that computation can address, perhaps one of the most difficult is the task of dealing with how humans actually use language. While a great deal can be gleaned from a variety of bounded events and actions—for example, by limiting the possible responses to a question, much more can be learned when we allow humans to produce the texts they wish to produce and then we as analysts set about finding better ways to understand them.

## Objectives

This independent study is an introduction to text analytics, aka text mining, with particular emphases on texts and analytical outcomes. It is designed to familiarize participants with the many dimensions of addressing text as data, from text processing to vector semantics to recent developments in AI. The objectives are straightforward: understand the basics of natural language processing, develop approaches to text processing with an especial focus on a corpus developed by participants (either individually or collaboratively), and to communicate those efforts effectively both in language and through visualizations.

As participants work through the course, they are expected to:

1. understand the basics of text processing in Python,
2. build upon those basics to develop approaches to text     processing,
3. apply those approaches to a set of texts (a corpus),
4. develop a corpus of their own and articulate the better     approaches to that corpus,
5. use the methods we have explored to map that corpus and to     derive interesting insights, and
6. communicate those insights in research notebooks that are     richly reported with code that is clearly commented.

## Requirements

It is highly recommended that participants get access to one of the following books to guide them in their journey. (In fact, really having access to two or all three is better so that you can begin to see that there is no one approach to text analytics.) 

Karsdorp, Folgert, Mike Kestemont, and Allen Riddell. 2021. *Humanities Data Analysis: Case Studies with Python*. Princeton University Press.

Bengfort, Banjamin, Rebecca Bilbro, and Tony Ojeda. 2018. Applied Text Analysis with Python: Enabling Language Aware Data Products with Machine Learning. O’Reilly Media.

Grimmer, Justin. 2022. Text as Data: A New Framework for Machine Learning and the Social Sciences. Princeton University Press.

We will also be using the following book, which is also available for free as a website–the URL is included with the information.

Bird, Steven, Ewan Klein, and Edward Loper. 2009. *Natural Language Processing with Python*. O’Reilly Media. [https://www.nltk.org/book/](https://www.nltk.org/book/).

Jacob Perkins, author of *Python 3 Text Processing with NLTK 3 Cookbook*, has demos on stemming and lemmatization, sentiment analysis, tagging and chunk extraction, and phrase extraction and named entity recognition. [URL](http://text-processing.com).

We will, as time permits and inclination and interest suggests, read broadly from corpus linguistics, corpus stylistics, information and data science. Successful participation requires that you keep up with the reading.

## Setup

This course requires the use of **Python** and that participants are able to install libraries and other resources as needed. Much of this package management can be handled by **mini conda**, a package manager accessed through the CLI, so it is expected that participants are comfortable with their operating system’s terminal or command shell interface. (More advanced participants will perhaps want to edit their config files.) We will use Jupyter notebooks both for their ease of use but also for their ability to create complete documentation solutions: all assignments will be Jupyter notebooks. Code for the class is maintained on a **GitHub** repo, and participants will commit their own code to a course repo designed to make it easy for others to see their work.

## Assignments

More than anything, this is a course where participants *do* things: from start to finish, the course is a series of activities designed to give you a sense of how to think about texts when you are doing *your* *work*. While we begin with some toy corpora to expose you to ideas and issues associated with text analytics, the goal of the course is to have you develop a corpus of your own, either individually or collaboratively, to perform some analysis, and to report your findings in a clear and cogent fashion. (See section on criteria below for details on how assignments are graded.)

**Quizzes & Participation**. At various times during the semester participants are asked to write on topics that have been covered in the preceding weeks. The writing is sometimes on paper (usually individually) and sometimes it is on the whiteboard either with a group or to a group. The focus is not on neither correctness nor exactness but simply on talking your way through a problem. The assignments may include pseudo-code (and/or code) as well as comments that explain not only the code but the concepts and methods at stake. E.g., if a step in the overall workflow removes stopwords, participants are expected to explain how and why this is occurring.

## Evaluation Criteria

This independent study will be focused on working in interactive notebooks made possible by the Jupyter framework. All work will be done and kept in Jupyter notebooks, and one of the goals of the study is to familiarize participants with better practices.

**Code/Approach** (50%): Does the code produce useful results? Is it properly documented with #comments and doc strings? Does it use appropriate data structures?

**Write Up** (50%): Is it clear what was done and why? Does it adequately cite resources used? Does it adequately cite sources, references, and code adapted? Does it include some evaluation? Is there any analysis of errors? Does it point out any remaining issues? Is it formatted correctly?

In general, my expectation for research notebooks are:

| **DIMENSION**      | **EXPECTED**                                                 | **ACCEPTABLE**                                               | **UNWORKABLE**                                               |
| ------------------ | ------------------------------------------------------------ | ------------------------------------------------------------ | ------------------------------------------------------------ |
| ***Structure\***   | The notebook has a clear structure with headings  and explanatory paragraphs followed by code blocks that do what the  description says. The code blocks are followed by text blocks that discuss  the results. | There are headings that indicate sections of work.  Small blocks of text attempt some explanation. | There is no clear structure. One block tumbles  after another. There is no way to scan the document. |
| ***Text Blocks\*** | The text blocks (cells) are used to explain a  larger idea, to work through the implications for the code to come, and to  work through pseudo-code as necessary. Follow-up text blocks note the results  and discuss what changes need to be made. (This can be in the form of “When I  first ran this with this code or these parameters, I got these results and I  made these changes.” | Text blocks explain working code but little more.            | At worst, text blocks are not used. Almost as bad  are poorly written text blocks which make no attempt to explain the analyst’s  thought processes. |
| ***Code Blocks\*** | First and foremost the code is commented and it’s  clear what lines or blocks of code is doing. In the excellent category, even  the imports are commented! The code itself is “Pythonic” and uses vertical  spacing to increase readability. | Comments are brief and do not cover all aspects of  the work. The code works, but it is not easy to follow. | Code lacks comments and/or is jumbled.                       |
