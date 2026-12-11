# Debuggy: Your Rubber Ducky Consulting Bug Detective
A debugging assistant inside a [learn-to-code game](https://github.com/yanamal/JSWorld) which helps players debug by understanding, not by guessing or memorizing.

<img width="441" height="388" alt="debuggy_screenshot" src="https://github.com/user-attachments/assets/721e6bb4-609f-4c56-800f-89002256cf1d" />

## Overview

Conceptually, Debuggy works by collaboratively building out a 
tree-like structure of "deductions": clues or questions that may help 
understand the current bug. The player directs the process by choosing a
 deduction to expand on. The player can either type in their own 
follow-up deduction, or simply ask Debuggy to expand further on a 
particular point. Either way, Debuggy responds to the player's move by 
generating more clues and questions that are relevant to the deduction 
that the player focused on.

The front end of Debuggy manages the current deduction tree other 
relevant data. When new deductions are needed, the front end requests 
them by passing all relevant information to the debuggy endpoint.

The "back end" is a simple Cloudflare Worker AI endpoint. It uses the
 passed-in data to construct a prompt, and then sends it to the Gemma 4 
endpoint that's hosted on Cloudflare itself.

Cloudflare's AI model hosting has a generous free tier which is more 
than enough for simple prototyping and proof-of-concept apps. And since 
the concept is proven using Gemma, future iterations could easily be 
implemented as entirely local apps, or apps that use custom fine-tuned 
versions of Gemma.

## Debuggy Design Considerations

Debuggy's design is deceptively simple; it is built on [years of my own research](https://scholar.google.com/citations?user=mgRRgOAAAAAJ&hl=en) on beginner debugging practices, and providing debugging assistance to beginners.

Although JSWorld as a whole also comes out of very concrete design 
principles, here I will focus on Debuggy specifically.

### Encouraging good debugging habits

In my [previous studies](https://dl.acm.org/doi/full/10.1145/3699538.3699562), I found that beginners tend to have counterproductive debugging habits:

- They skip reading exception messages or unit test results in favor of staring at suspicious lines of code
- They fiddle with the code without understanding what's wrong
- They stare at the code in silence instead of discussing it with each other

When they make the opposite choices (examining the output, 
understanding before editing, and talking to each other), they tend to 
find the bug much faster. So why do they keep gravitating toward the 
"bad" practices?

I think these counterproductive practices feel like tempting shortcuts: it's **easier** to look at a suspicious line of code and make an edit that *might* work. And importantly, this behavior is **intermittently reinforced** - sometimes it actually does work!

Trying to read though the exception stack trace and understand what 
it means by "list indices must be integers or slices, not str" (for 
example) feels like a big investment of time and effort. Speculatively 
editing the line of code that triggered the exception feels easier; at 
the time, the beginner doesn't consider whether this might introduce new
 bugs, or lead them on a wild goose chase. And by the end of that wild 
goose chase, they probably don't remember or even realize that it all 
started with speculative code fiddling.

So, Debuggy is designed from the ground up to **reduce the friction** for using effective debugging practices:

- It focuses explicitly on **understanding**, and away from making code changes: "you are a detective, not a repairman. Your job is to uncover the truth, not to fix it."
- It is explicitly instructed to **interpret the output** for the player:
    - "include at least one clue that interprets the exception message in plain English" (when there is an exception)
    - "include at least one clue that describes the difference between
    what happened, and what should have happened." (when there was no
    exception or error, but the result was wrong)
- It is structured as a **dialog** with the player, where the player makes the decisions on how to proceed with the investigation
- It presents the process through the lens of being a detective, investigating, and uncovering clues. Solving mysteries is fun!

The idea is that using Debuggy helps the player **internalize**
 these practices as something that will actually help them solve their 
problems. Once they have that internal understanding, they are hopefully
 more likely to use them even when there *is* more friction.

### Individualized help is powerful

If you've ever taught in a classroom, you may be familiar with this 
scenario: You write an important piece of information on the whiteboard.
 You point it out to the class and they start working. Then a bunch of hands go up, and you have to 
go around and individually tell each student the same thing you've just 
written on the whiteboard. 

Why did they only see the information when it was delivered to them individually? When the students receive the information as 
an answer to their specific question, they are able to understand and 
use it. But when the information is something that's for "everyone", 
they may not parse it as relevant specifically to them.

Conversely, I've lost count of the number of times I started typing a
 bug description into my coding assistant, and solved it myself halfway 
through, because describing the bug suddenly made the solution obvious. 
Rubber Ducky debugging is more effective if you **know** the rubber ducky can talk back, regardless of whether it actually **does** end up talking back.

So, just having an assistant that the player **believes** can address their individual problem is inherently helpful. The challenge, then, is not undermining that belief.

### AI-enabled Socratic Tutor ≠ AI that is told "You are a Socratic tutor"

Giving an LLM a specific role is a popular and often effective way of
 nudging it toward behaving in a desirable way. But telling the LLM "You
 are an expert in X" does not magically give it new expertise in X. It 
just focuses its attention on imitating what **it** thinks an expert in X would say.

My previous experiments suggest that an LLM's idea of a "Socratic 
tutor" - that is, a tutor who teaches through asking questions and 
helping the learner *discover* the answers - is often counterproductive in the context of actual learners trying to learn good debugging practices.

LLMs that think they are tutors feel like they **know** 
the "correct" answer, and really want to lead the student toward it. 
They are prone to "Socratic" questions like "I wonder if the bug is that
 [description of bug] and if we should fix it by [description of code 
change]?"

Since LLMs are often trained on "good" code, beginner bugs (and the 
esoteric nature of beginner-written code) stick out to them like a sore 
thumb. So the LLM will take any excuse to try to drive the code toward a
 more "correct" and "standard" state.

This is another reason that Debuggy's instructions are carefully written to direct the focus **away** from editing code, considering solutions, or even evaluating the code in any way. JSWorld **as a system**
 is designed to teach programming in a Socratic way. Debuggy is an 
important, but intentionally constrained, part of that system.

### Don't leave the AI in charge

There was another persistent failure mode in my previous attempt at a
 "Socratic" LLM assistant. It got carried away being "Socratic", and 
ignored instructions and constraints such as (paraphrased):

- "Once the student answers this specific question, let them through to the next stage"
- "No, seriously, did they answer it? If not, what is unanswered? if so, set the 'next stage' flag and **let them move on**!"
- "…Do you even remember the original question that the student was supposed to answer?"

I did a *lot* of prompt engineering to mitigate this issue, 
since the LLM would just refuse to let the student move through the 
intended stages of the app. I finally got it to work more or less 
consistently. Then I had to "upgrade" the LLM to the next version. That 
version reverted back to ignoring all of the carefully prompt-engineered
 instructions and reasoning steps that held the previous version at 
least somewhat in check.

The real solution - as implemented with JSWorld and Debuggy - is to 
design the system as a whole in such a way that progress is never gated 
by the AI. The AI is there to help **if and when the player needs it**.

### Give the AI exactly the knowledge that it needs

An LLM's behavior on the same task can vary wildly depending on the specific context you give it. This goes both ways:

- **Don't** give the AI information that will nudge it toward solutioneering (e.g. canonical solution code)
- **Do** spell out information that helps it correctly
reason about the situation. For example, in the description for the
"zerro" puzzle, I spell out the expected approach for drawing a "z",
(e.g. "diagonal line (where if x1 < x2, then y1 > y2 and vice
versa)"). This helps the AI reason about the slightly unusual coordinate system being used.

If the distinction between "canonical solution" and "expected approach" sounds nuanced - Yep. It sure is.
