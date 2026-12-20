---
title: 'A New Powerful Operating System for Mobile'
description: 'A very flexible, powerful, but safe mobile operating system'
pubDate: 'Dec 19 2026'
---

It's been a few months now that I've been reading about operating systems under the hood. It was always interesting to me to know how Android is different from a Linux distribution like Fedora, so I started studying Linux first and tried to compile it with different configurations, and then started to experiment with Android itself. But then I came up with an idea of making a new operating system that is very powerful and very flexible for users, in a way that users can change most of their apps very easily. The architecture and idea are discussed below.


### Flexibility: An operating system for the AI era

It's been a while that people have been asking the question "What should an operating system powered by AI look like?" Google has answered it by adding Gemini to Android, and Apple has used Siri AI, but is adding a chatbot that can work with apps the whole power of AI for mobile users? I think there can be much more to it.

An AI model can be trained to find malicious apps while they are being installed, so we can give the power of an open market instead of closing the store (like how Apple is doing), so people have much more freedom to install apps. AI can read Java bytecode and also trace all functions statically very well; it can understand the reason behind a function, or even highlight any function that is trying to bypass restrictions, from both Java bytecode and native binaries, by function calls, syscalls, etc. So a well-trained model can do a very good job of finding malicious apps. It is not just black and white, so the model can report to the user that this app is 60% likely to be malicious, so if the user needs to install it, he can put it in a sandbox. The sandbox can't access anything outside of the box; any syscall will be recorded and responded to with semi-random data. If the user needs to give it access to something, the host can give it some real data if the user wants, e.g. an offline image editor that only needs a picture to work on: the user can provide the picture securely to that sandbox. The sandbox can be as strong as a virtual machine with KVM or as simple as a container on the host kernel.

Users need to add some functionality to some apps that they are using daily. E.g. my wife is using an expense tracker; the app is very simple and she is used to it, but the app doesn't have search. She usually puts a lot of description on every expense (it's more like a diary :)) and she has needed that feature for a long time. The app is not open source, and the app is also quite old and no one is supporting it. In my opinion, she must be able to add this simple feature easily; finding another app and transferring all the data that has been inserted into this app over the past 10 years is not easy at all. I don't think the solution is going to use 10 apps and give each app 1 month of trial to find the app that fits your needs.

I'm using my electricity provider's app to see my usage, but unfortunately it's in Danish and it doesn't support English. That is one of the most annoying things: I can't translate it easily like how I do it in a browser, so I could only translate some of the things, and I'm currently using 10% of the features that the app offers. It's terrible for user experience.

One of my friends told me he watches series on his TV and he is used to watching everything at x2 speed, so he wanted to make it easier and had to patch the APK using AI to add the feature to press "2" on the remote for x2, "3" for x3, and "1" for playing at normal speed.

I think one of the biggest promises of AI was to make these kinds of things possible for users (making life easier).

### Powerful: Running Linux, Android, and WASM natively

To make it simple, Android is Linux + the ART runtime, so its native apps are written in Java (Kotlin) and compiled to DEX (ART bytecode). But Android doesn't allow us to run normal Linux apps and utilities. It's a decision made by Google to give less power to users, since it could probably break many things.
But let's think for a moment: what if we run Linux + a runtime supervisor?

An operating system that can have apps from different platforms natively, just by installing their runtime. Wanna run an APK? Install the ART runtime. Want to have WebAssembly + WebGL run natively as apps? Just install its runtime. Are you a fan of Java with Java Swing? Install the right runtime and have Java apps directly.

Why should a mobile operating system limit you to only installing the apps that are made for it natively, and put up a gateway, so-called Google Play / App Store, to review all the apps?


### Safety: Apps can decide how much flexibility they give to users

What does security mean for an app whose code is already in the hands of users and runs on the user's phone?

Security for apps on the client side has 3 sides:
- Obfuscating the code to make it hard to read and prevent misuse (such as modification and/or figuring out a proprietary logic/algorithm).
- Connecting to the server securely, in a way that the server can make sure the data that has been sent is not modified.
- The app should make sure it is running on a device that is safe enough, so it can store files in a private directory that no other app, not even the phone's owner, can access. Apps should be able to ask for a hardware-backed private key and, in some cases, a certificate that shows the device and the boot process are legitimate.

So some apps do need to make sure they won't be compromised by other apps on the phone, but some other apps need to make sure even the owner of the phone can't access their data (assume an app whose users can download books to read offline, but the books shouldn't be shared, so even the owner of the phone shouldn't have access to that specific directory).

But there are many apps that don't need that much restriction, e.g. a simple gallery, a music player, or an app that cleans up space; they use your data and represent it in a more accessible way. I call them "Utilities" here.

So I categorize so-called apps into 4 types:
* Banking and financial apps with restrictions that should be kept safe
* Proprietary apps that are connected to a server, like my electricity provider, my robot vacuum, my soundbar app
* Apps that neither connect to a server (for their main data) nor access anything on my phone, such as expense trackers, notes, todo apps, etc. These apps usually have a local database and their data comes from our input.
* Utilities, which are the kind of apps that need to access my files, SMS, and photos to be able to do their main job, such as a gallery, music player, or SMS app.


And I think, except for the first one, the other 3 types can securely follow the architecture mentioned below.


### Architecture

The idea is to have apps as two parts:
* Servlet: keeps the main logic and exposes APIs to the UI, other apps, and AI
* Applet: the front-end part of the app that includes the user interface and the way to connect to a specific servlet

So apps will separate their logic and their user interface. The difference from a front-end on the web is that an applet can't open a socket or get its data directly from the internet; it's just bound to a specific servlet and can use its exposed API.

Servlets are directly tied to a domain name, so you will know you are downloading e.g. Spotify and this is the correct servlet, not a fake or modified one. The official applet comes with its servlet and it's always kept as the fallback. Now if the user wants to change something, he should be able to ask AI to make something on top of the official applet. The system will keep the user's request and not just the changes. Now the user can change the colors, re-position buttons, make the app simpler, or add some feature such as searching in the library (if the servlet exposes that or it can be achieved by combining multiple APIs). AI is also able to use the servlet APIs directly; these APIs are made to be accessible to the user in all possible cases and interfaces. So the user can ask AI to make an applet that mixes the data of two apps, or migrate the data from one app to another app.

Servlets need permission to access other servlets' APIs, but they're always open for the user.

Any update of a servlet causes a verification of all the applets and servlets that are bound to it, and any breaking changes will be reported to the user, and the user will have the option to update all the dependent applets. Since the requests to change the applets are stored, they can be reapplied by AI after a breaking change.

The rule is that there are no sideloaded applets except prompts. So it is the user who asks for the change, or if he doesn't want to change it and there is a change out there that he wants, he can have the prompt as a file, and AI will highlight the important points of the change, and after a confirmation the user can apply it to his/her version.

This is the whole point of AI in this OS: AI will read the code, read the applet prompts, patch things, and make a new app that works with a different servlet. So there is a very highly skilled technician on everyone's phone that promises a very flexible but still very secure experience.
