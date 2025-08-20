# Frontend Interview

1. [Overview](#overview)
2. [Logistics](#logistics)
3. [Instructions for Candidates](#instructions-for-candidates)
4. [Instructions for Interviewers](#instructions-for-interviewers)
5. [Evaluating Candidates](#evaluating-candidates)
   1. [Phase 1](#phase-1)

## Overview

This repo contains instructions on conducting technical interviews for frontend developers.

We ask the candidate to write code as if they were at work. The goal is to end up with code they'd be happy to open a PR with, not to get through as much of the project as possible. It's important to tell them this at the beginning of the interview.

The interview is "open book", so candidates are allowed to use any & all resources. All candidates should know React, but some may not know TypeScript. You, as the interviewer, should also offer yourself as a resource.

This repo can be run via:
```shell
npm install && rpm run dev
```

If you run into any problems, please reach out to Anna.

## Logistics

The interview itself is conducted using codesandbox.io. The repo has setup instructions and you can work with the candidate to create a sandbox account and fork the repo: https://codesandbox.io/p/github/meetmae/react-interview-v2-/main (click link and press fork button).

At the start of the interview, join the Zoom and ask the candidates to share their screen.

Please take notes with the intention that other team members can use them to evaluate the candidate.

## Instructions for Candidates

It's important to make the candidate comfortable, so we can see their best efforts.

1. This interview is not meant to be stressful. Rather, we want to see how you work in a practical way.
2. We want you to write "professional" code. Write code that makes you proud to open a pull request.
3. You may use any resource you would at work. I (the interviewer) am also a resource!
4. Don't hesitate to ask for breaks, etc.

## Instructions for Interviewers

1. Let the candidate do the work. It's tempting to correct their mistakes, give them suggestions, or generally be "too helpful". We want to see their work process first and foremost.
2. Ask them to think out loud.
3. Offer a suggestion or criticism at some point. Seeing how they handle criticism will help us understand what it's like to work with them as a teammate.

## Evaluating Candidates

After the interview, you should look at their code together with another engineer.

Here's a non-exhaustive list of things to look out for.

### Phase 1
If the candidate _did not_ do any of the below, and they have time left, try and suggest improvements and see how they respond.

For code related to interacting with the API...
- Did they define a type/interface for the response data structure?
- Did they use `async`/`await`?
- Did they handle possible API errors?
- Did they move API related code to its own file?

For the React code...

- Did they use a combination of the `useState` and `useEffect` hooks to fetch & store the API response?
- Does the app render a blank screen while waiting for the API response? If so, suggest they render what they can before we receive the response.

For typescript
- Are they doing "type driven development".
- Are they hovering over the functions in external libraries to understand the types (or getting types some other way).
- Are they able to understand type errors and resolve them?
- Are types an afterthought or get in the way for them?

For the HTML/CSS...

- Did they choose sensible HTML tags for the elements, or is everything a `div`?
- Did they reach for modern CSS APIs like `flexbox`?
