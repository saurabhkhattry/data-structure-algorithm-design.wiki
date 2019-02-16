After learning all the cool things you can do with code, writing documentation might seem a bit stale. In this course you'll be cooking up your very own readme file. You'll learn what documentation is and why it's an important part of the development process and you'll be able to incorporate it into your projects moving forward. This course is relevant to anyone who either writes code or works with others who do.

### Navigate this page:
1. [Introduction](#Introduction)
1. [Anatomy of a README](#anatomy-of-a-readme)
1. [Documenting a growing codebase](#documenting-a-growing-codebase)
1. [Basic Markdown Syntax](#basic-markdown-syntax)

# INTRODUCTION

READMEs are a type of documentation that are mostly used for small projects.

A readme file's a convention that's existed since back when computer programs were written with punch cards.This single file contains relevant information about the other files in a project's directory. Readmes are so common that you may have encountered one of your own in the past when installing something on your computer. Its name exists, usually written in all caps to stand out in a directory so that users would be more likely to read it.

[factory_girl](https://github.com/thoughtbot/factory_bot) is an open source project maintained by a development shop called thoughtbot. Without knowing the specifics of what this project does we can see that this file is broken up into many small chunks. Each one of them is very clearly defined and readable. At the top we can see some links to more external documentation, some installation instructions, and then underneath we can find some essential additional information along with information for how we can contribute to the project. At the very bottom is a section that links out to the license and all the licensing information. So without knowing what factory_girl is or does we can assume that if we wanted to use it we'd have all the information we'd need to get started right here.

# ANATOMY OF A README

A readme should provide just enough context to get a user up and running with your code. Keep in mind, we are writing this for other humans. We'll start with a title and a description. A sentence or two will work just fine, but be sure to capture the spirit of your project clearly and concisely. This will help frame the reader's experience when going through your documentation. If you're feeling extra fancy, you can include your project's logo, if it has one.

Next, include any information that is absolutely necessary for understanding your code. This may be dependencies on other software or libraries, installation instructions, common usage, or known bugs. It's worth mentioning, once again, that there's no formal standard for what a readme should look like. Don't feel pressured to make your readme any particular length. Some can be extremely short, while others will need to be much longer. It just depends on your project. The important part is that you communicate clearly and concisely any information that is essential for the user. And that you don't make any assumptions about what the end user already knows. It's up to you to decide what is and isn't essential information.

A few good questions to ask yourself include, what are the exact steps that need to be taken to get this code base up and running? What should they already have installed or configured? What might they have a hard time understanding right away? Often, developers will include a, getting started, or installation section, to help with any initial setup that may need to happen before using your code. If it's helpful, include example code to better illustrate your end user's proper usage of your code. It's important to be mindful of the assumptions you make about what the user's expected to know.

Remember, you're familiar with your code already. So think about it from the perspective of someone who's never seen this before. For instance, if I were making eggs Benedict and my recipe called for a poached egg, I might be alienating new chefs by not explaining what a poached egg is. Ultimately, the amount of detail that you choose to include is up to you. But for particularly difficult concepts, it might be a good idea to include some extra detail.

# DOCUMENTING A GROWING CODEBASE

As your code base grows, you may find yourself needing to re-evaluate what information is essential for your documentation. Deciding what goes into your readme is entirely up to you. But let's go over a few common sections and then use cases in a readme. Including copyright or licensing information, or at least a link to it, is always a good idea, no matter how large or small a project.

By default, you retain full rights to your code even if you don't include a license, but it's a safer bet to be explicit about this. Often, what you really want to do though, is allow others to contribute to your project. In this case, it's super important to include a license. You can choose to include the full license in your readme itself, or you can link out to it from your readme. Choosing which license is a bit beyond the scope of this course, but I've included a link to a handy resource in the instructor notes, appropriately titled choosealicense.com to help you out with this.

In the spirit of contribution, if you have a preferred way for others to contribute to your project, the readme is the right place for that, too. Briefly outlining simple steps, a style guide or whatever information you'd like others to know about contributing, is a great way to make your project more accessible for those wanting to help.

Some services, like ones that check to see if all your tests are passing, will provide special graphics, known as shields, for your readme's. These shields are useful because they're provided by a third party, and let your users know helpful information about your code. If this seems a bit confusing for now, don't worry too much about it. I know when I started writing documentation these really confused me because I thought I needed to have them. Once you've written lots of tests in your code, these shields will become useful. But when you're just getting started, don't worry too much about it.

A word of caution, don't make your life more complicated than it needs to be. Allow your documentation to grow with the code base and only add new information as needed. We've looked at just a few potential sections you might want to include in your readme as you document your code but don't limit yourself to just these. As your code base grows, which sections might also make sense to add to your readme? Known bugs, frequently asked questions, press that your project has received, a table of contents or pictures of your cat. Select as many as you think apply.

# BASIC MARKDOWN SYNTAX

## Markdown
Markdown is a light markup language often used for READMEs (though you'll find other use cases for it, too!). It is fairly straightforward, and much of the syntax is intuitive.

But as it turns out, there are many different dialects of Markdown, just like in a spoken language. Each of these dialects is known as a flavor of Markdown. Most of these dialects are pretty much the same, with only minor differences.

Since your READMEs will ultimately end up on GitHub, we'll be using **GitHub Flavored Markdown**. I've included a link to the full documentation for it in the instructor notes (and we'll be using that later in this course), but I'll get you started with a quick crash course.

### Feeling Bold?
To make text **bold**, surround it with double asterisks. So this code:
```
Isn't today a **wonderful** day?
```
becomes: Isn't today a **wonderful** day?

This reads a bit more nicely than a ```<strong>``` tag would in HTML, and takes considerably fewer keystrokes to type out.

### _Italics_, I tell you!

To _italicize_ text, surround it with underscores. So this code:
```
And in that moment I thought to myself: _Did I turn off the stove?_
```
becomes: And in that moment I thought to myself: _Did I turn off the stove?_

Much like the previous example, this code reads much more like English, which is great for when you're skimming the original document.

### To code, or not to code?
Inline code is useful for indicating that you're writing code and not a regular word. For this, you'll surround text in backticks (`, not a single quote). So this code:
```
You should use the `strong` tag.
```
becomes: You should use the `strong` tag.

...which makes much more sense than "You should use the strong tag."

### The Title Sequence
Headings are even simpler! For h1 through h6 tags, all you'll need is a # before your text. The number of #s you include tells Markdown which header tag you're using. For example:
```
## This is an h2.

### This is an h3.
```
becomes...

## This is an h2.
### This is an h3.

### Lists
```
* This is a list
* This is second item on the list
```
becomes...

* This is a list
* This is second item on the list

### Links

Sometimes we need to add links to our documentation. We can do it in the following way:
```
[Saurabh Khattry](https://github.com/saurabhkhattry)
```
becomes ...

[Saurabh Khattry](https://github.com/saurabhkhattry)

Let's practice!

Here's a link to the basic [Markdown documentation](https://help.github.com/articles/getting-started-with-writing-and-formatting-on-github/). You can also check out the differences in GitHub flavored Markdown [here](https://help.github.com/categories/writing-on-github/).

