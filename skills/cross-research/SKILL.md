---
name: cross-research
description: seek and answer or provide options, backed by research. Emphasize industry standards, relevant best practices, and diverging approaches. ... #TODO: improve the description
disable-model-invocation: false
---

# Cross Research

... # TODO

## Goals

... # TODO

## Non-Negotiables

... # TODO

## Input

... # TODO

## Output

... # TODO

## 0. Identify The Output Type/s

... #TODO: I think it makes sense to identify the type of output or outputs that are being looked for from the research at the beginning because I think it's helpful to have that inform the actual research process that will be run once the scope playbook are run just because like if I'm thinking about like I'm when I'm going to go do research like the type of thing that I'm looking for which could be like example examples or answers are making a specific choice like that informs how I'm gonna do my research so it's good to know that beforehand. Also in addition this section should also figure out if the output is supposed to be saved or if it's just temporary like maybe the user thinks, though or not necessarily the user cause agents can call this too but like maybe this information is probably gonna be needed to be referenced for like some other decision or research thing that comes up later, so maybe you wanna keep a record of what you've already figured out so you don't have to go do everything from scratch again so there needs to be either implicitly or explicitly in the input I think I'm thinking probably explicitly you'd have to mention like oh I want this to be saved cause I just don't want to be saving like a bunch of **** for no reason. Additionally, it can identify like based off of the output like the blank templates and it'll be using where to find those just create like a blank one, especially if it's gonna be saved. I guess it is possible too that like there's no intended output. It just wants to get like in-depth researched understanding of something in the mind I guess but at that case like it's better to just use an output I would imagine like an explanation or principles or something, but maybe like it doesn't follow any of those yeah actually that's another good thing is if it doesn't follow any like known playbook for result types I gotta figure out what to do in that off case yeah I'm not sure if I decide that like OK no all of them have to be given like some at least one output type if it's asking for output types yeah.

## 1. Chose A Scope Playbook

GOALS:
* Determine if the scope of the input **research request** is broad or narrow.
... # TODO: add research request to the glosery as the input request to a call of the cross-research skill.
* Run the corresponding "scope-*" playbook.
... # TODO: note that multiple scopes sould run if the input has bolth braud and speciffice objectives

STEPS:

### 1.1 Identify The Scope

... # TODO: consider the input and identify first if there's kind of like different scopes involved, for example like you could have an input where it's asking broadly about one thing but then like another thing is very specific like maybe he wants you to make a very specific choice but it also wants the background context of like a really broad thing or maybe like the principles of abroad thing so then it's kind of two different subsections of what you're researching. Maybe that's that's actually the better way to do it first before you identify scopes I want you to kind of. I basically break it down into subsection so if there's like clear, I guess parts to the request then separate those and identify scopes for each of those parts like what I said before would be different like if maybe the user is asking hey like explain the principles of such and such and then create recommendations for this specific choice based off of those principles then that's clearly two different subsections so your first principles I'm gonna just assume it's abroad topic that's a broad thing so that's gonna be like one of your scopes, but then the other thing is very specific like it's asking you to make a specific choice or not. A choice provide like kind of like the best options of what you would go with in this scenario based off of the other stuff. So I guess here now thinking about the types of prompts that you could give it's also important to understand the relationship between like the different sections of the request like in the example I just gave is very obvious that the broad research should be done first such that it can be used to inform the next portion of the research. I need to kind of figure out like what's going to define a narrow scope versus a broad scope and what things should kind of default to yeah that'll kind of depend on how the playbook start turning out once I work on those so I'll come back to what the kind of default thing should obviously like there's some really clear things like if the user if there's like a portion of the prompt that's asking to make a specific choice or give a specific answer to a question that's very specific to like a very specific thing or a very specific problem that is occurred like in the code base for example, that's obviously narrow. That's not brought at all, but maybe there's like a section on background research that's broad actually no I would still I would count that entirely as narrow because I think it should be based on like the outcome that you want so yeah so scope is gonna be defined based on outcome that you want so for example, like if you think about it, doesn't make sense to base it on general research because say that you're told to research took a broad topic but it's in context of like you got to solve this narrow problem after well that's gonna inform how you're gonna do your broad research so it's different and you're gonna follow the narrow playbook not the broad playbook in the narrow playbook. I will make sure can include like broad research but it's going to be targeted towards dealing with whatever the narrow thing is where I think broad research is more like research for the sake of researching like getting a grounding and understanding, so this could be things like what are the principles of this field what are the general things I should keep in mind if I want to build something like this again in that case it depends on what this is like if this is a very specific project, but if this is just like abroad type of thing like a project, then that's still broad. I guess there's kind of some nuance here but there's like there's clearly things that are really obviously considered narrow like any like if it's for a specific task it's narrow. It's if it's to make a specific choice it's narrow.

### 1.2 Run The Scope Playbook/s

... # TODO: they should be including stuff like where you're gonna find the playbook what section is including running them again we're like assuming that you've already determined which one or ones need to be run in the last step. Also, in the last step you probably like if there are multiple that need to be run like you need to have a plan for like you and what order are we gonna do this like how do they relate etc. but we're gonna assume you have that figured out and then here is basically just about like the definition for like OK how do we implement t? I guess kind of like how do we retain information because like again if you're using different scopes and like you've got multiple going on again as I said like it's possible that they inform each other so maybe you want to keep it in memory, but I don't know entirely like it might be counterintuitive and it might end up just being that you can pretty much just do one scope cause if it's narrow I think it is largely like unless maybe it's explicitly said otherwise I think it's largely assuming that the background information that's broader is just to inform the narrow section yeah.

... # TODO: not sure if there is more to come ...