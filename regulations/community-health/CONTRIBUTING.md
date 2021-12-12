# How to contribute to ComPriFacNot #

Language: :uk: **English**  
Author(s): see [git history](CONTRIBUTING/_history)  
Version: 1.8, 2021-12-12  
Since: 1.0, 2021-12-06

## 0  Table of Contents ##

- [How to contribute to ComPriFacNot](#how-to-contribute-to-comprifacnot)
  - [0  Table of Contents](#0--table-of-contents)
  - [1  Intro](#1--intro)
  - [2  Contribute (ask) questions or ideas](#2--contribute-ask-questions-or-ideas)
  - [3  Contribute issues](#3--contribute-issues)
    - [3.1  Preparation](#31--preparation)
      - [3.1.1  Check if security vulnerabilities](#311--check-if-security-vulnerabilities)
      - [3.1.2  Check if duplicate](#312--check-if-duplicate)
    - [3.2  Creation](#32--creation)
  - [4  Work on issues](#4--work-on-issues)
    - [4.1  Pre-processing](#41--pre-processing)
      - [4.1.1  Assignment](#411--assignment)
      - [4.1.2  Status "▶ In progress"](#412--status--in-progress)
    - [4.2  Processing](#42--processing)
      - [4.2.1  Changes on Wiki](#421--changes-on-wiki)
      - [4.2.2  Changes on Code](#422--changes-on-code)
        - [4.2.2.1  Create topic branch](#4221--create-topic-branch)
        - [4.2.2.2  Programming and coding](#4222--programming-and-coding)
        - [4.2.2.3  Create pull request](#4223--create-pull-request)
      - [4.2.3  Validate](#423--validate)
    - [4.3  Post-processing](#43--post-processing)
  - [5  Outro](#5--outro)

## 1  Intro ##

Our community is really glad you're reading this, because we need volunteer developers to help this
project come to fruition.

There are mainly three ways to contribute:

- [Contribute (ask) questions or ideas](#2--contribute-ask-questions-or-ideas)
- [Contribute issues](#3--contribute-issues) and
- [Work on issues](#4--work-on-issues)

## 2  Contribute (ask) questions or ideas ##

There is a [discussion forum](../discussions) where you can contribute (ask) a question
(category "Q&A") or contribute an idea (category "Ideas").

Please search if someone else asked the same or a similar question or had the same or similar idea
already. If so, take part in that already started discussion(s). Else feel free to create a new
discussion. In Germany there is following saying:

> *There are no stupid questions, only stupid answers.*

And sometimes

- questions trigger answers
- answers trigger ideas and
- ideas trigger feature/enhancement requests.

So even something as simple as a question can be the beginning of something great.

## 3  Contribute issues ##

Did you find a bug or problem or have a feature request?

### 3.1  Preparation ###

#### 3.1.1  Check if security vulnerabilities ####

**Do not open up a new issue, if the bug or problem is a security vulnerability**, as everyone in
the world could see the vulnerability then and someone might exploit it otherwise; instead contact
one or more or all
[security officers of the community](/orgs/ComPriFacNot/teams/security-officers/members).

#### 3.1.2  Check if duplicate ####

**Ensure the issue is not already known** by searching under [Issues](../issues).

### 3.2  Creation ###

If

- it is no security vulnerability and
- you're unable to find an open issue addressing the bug, problem or feature request,

[open a new one](../issues/new/choose).

There are some prepared templates for common issues, e. g.

- bug reports
- feature requests

If none of these template matches your concern, choose the "other issue" template.

Complete the issue templates as much as possible and feel free to give additional information that
could improve the understanding of your matter and/or to reproduce/analyse the bug/problem.

## 4  Work on issues ##

### 4.1  Pre-processing ###

#### 4.1.1  Assignment ####

Nobody has anything to give away, especially no leisure for senseless duplication of work in a
community of volunteers. So to keep two or more people from working on the same issue unnecessarily,
assign the issue to yourself first. If the issue is already assigned to someone else, ask the actual
assignee(s) if you could overtake the issue. If the actual assignee(s) doesn't answer to your
overtake request within a reasonable time (minimum one week), contact one ore more or all
[community leaders](/orgs/ComPriFacNot/teams/community-leaders/members) to clarify the assignment
status of the issue.

#### 4.1.2  Status "▶ In progress" ####

Before you begin, set the status of the issue in the
[community project](/orgs/ComPriFacNot/projects/1) to "▶ In progress", so
that everyone knows that the issue is in progress.

There are three known ways to achieve this:

- In the [table view](/orgs/ComPriFacNot/projects/1/views/1) in the column "Status" you can alter
  the status of the issue to "▶ In progress"
- In the [kanban board view](/orgs/ComPriFacNot/projects/1/views/4) you can move the issue card
  to the column with the status "▶ In progress"
- In an issue on the right side in the field group "Projects" you can alter the status to
  "▶ In progress"

### 4.2  Processing ###

#### 4.2.1  Changes on Wiki ####

The [Wiki](Home) hat its own repository (not the code repository) with only one branch and no
possibility to switch on a branch protection, so there is no way to protect the changes by a review
process, so be careful when changing Wiki items.

#### 4.2.2  Changes on Code ####

The [Code](../) in contrast has the possibility to have two ore more branches (e. g. topic
branches). The main branch is write protected and can updated by pull requests only.

To change code you must create a topic branch first and merge the changes by a pull request into the
main branch afterwards.

##### 4.2.2.1  Create topic branch #####

There are two known ways to achieve this:

- On the [code root](../) click on the branches drop-down, in the field with the placeholder
  "Find or create a branch..." enter the name of the topic branch:  
  &lt;Your-GitHub-Name&gt;/issue&lt;Number of the issue&gt; (e. g. `Maria-Smith/issue4711`) -
  template is the main branch always (no topic branches from other topic branches!)
  After creating the topic branch fetch and checkout the topic branch locally.
- If you work with the Microsoft VisualStudio Code (VSCode) editor, there is a extension
  "GitHub Pull Requests and Issues" from GitHub. If you have installed, activated and configured
  this, you can directly create the topic branch locally from the issues list in your editor.
  The topic branch is created locally only at first, but after your first commit and push to remote,
  the topic branch is created on GitHub also.

##### 4.2.2.2  Programming and coding #####

Do the actually programming and/or coding to resolve the issue.

Some programming languages have code conventions yet. If so, they have to be followed to avoid
rejections by the code reviewers:

- [JavaScript and TypeScript code conventions](JavaScript_and_TypeScript_code_conventions)

##### 4.2.2.3  Create pull request #####

If you finished your work for the issue and have tested, commited to the topic branch and pushed to
GitHub, [create a pull request](/ComPriFacNot/ComPriFacNot/compare) from your topic branch into the
main branch and link this pull request with the related/concerning/underlying issue. Self-assign the
pull request and choose a reviewer. In the text of the pull request use additionally @mention to
create an automated mail to the reviewer. Optionally and/or in urgend cases you can send him a small
info e. g. via E-Mail, WhatsApp and/or Signal. Then set the status of the issue in the community
project to "⏹ Pull request pending" (analog to [▶ In progress](#412--status--in-progress)).

After the reviewer reviewed and approved your pull request, you can submit the pull request an
merge the branches.

Afterwards delete the topic branch (if not automatically done by the merge process).

#### 4.2.3  Validate ####

Some changes (e. g. GitHub pages) will become visible at the time when the main branch is updated.
Validate these changes timely. If the validation fails, try to fix the bug or problem as quick as
possible to avoid new bug and/or problem issues.

### 4.3  Post-processing ###

After successfully validating your work, set the status of the issue in the community project to
"✅ Done" (analog to [▶ In progress](#412--status--in-progress)), so everyone knows that the issue
is done, and finally arrange the issue card in the
[kanban board view](/orgs/ComPriFacNot/projects/1/views/4) in the "✅ Done" column, so that the
cards in this column are sort by issue numbers descending.

## 5  Outro ##

Thanks for your contributes in any form.

The ComPriFacNot community.
