# ProGylls — Product Management Learning Platform

**Kiran Kumar S · Independent product concept and local prototype**

## Overview

ProGylls is a guided learning product for people preparing to apply product management concepts in practical exercises and interviews. The prototype combines concise learning guides with drills, a case exercise, and progress feedback.

## Problem Hypothesis

Learners can find product management concepts in many places, but may need a more structured way to move from understanding a concept to applying it in a realistic scenario and reflecting on their answer. ProGylls explores that learning journey. This is a product hypothesis; it has not yet been validated through learner research.

## Proposed Learners

- People new to product management
- Aspiring PMs preparing for interviews
- Professionals transitioning into product roles

These segments are proposed for the concept and require validation.

## Product Approach

The prototype organizes practice as a sequence:

1. Create an account, choose a PM learning stage, and select a skill.
2. Complete a short pre-read.
3. Practice with a quick drill and review missed answers.
4. Work through a case simulation, gather evidence, and revise an investigation.
5. Review progress and XP.

The current case uses a fictional Swiggy checkout price-shock scenario. Learners compare cohorts, investigate possible causes, work through checkout branches, and self-assess a follow-up response against a rubric.

## Product Decisions

- **Practice after concepts:** Pair a short guide with applied questions so learners can use a concept soon after reading it.
- **Scenario-based learning:** Use a checkout investigation to practice reasoning with evidence rather than recall alone.
- **Retry and reflection:** Keep missed questions available for review and let learners rate their case response against explicit criteria.
- **Visible progress:** Use XP and a progress view to make completed activities visible.

These are prototype design choices, not proven learning outcomes.

## My Contribution

- Defined the product concept, proposed learner segments, and core learning journey.
- Structured the pilot curriculum and its activity sequence.
- Designed and built a local web prototype for onboarding, guides, drills, case practice, and progress.
- Iterated on practice content and learner flows based on prototype reviews.

## Prototype and Technology

The existing prototype uses HTML, CSS, and JavaScript with a local Python standard-library server for account creation, login, session cookies, and PM stage selection. SQLite stores local account data; answers, XP, and progress are stored in the browser. The repository also includes a minimal React and TypeScript starter for future development.

The prototype runs locally and is not a hosted production service.

## Current Status and Limitations

This is an active pilot with a limited set of implemented lessons and practice activities. Much of the broader syllabus remains a preview or future track. The concept has not yet been tested with target learners, and no completion, retention, interview success, or learning improvement results are claimed.

## Proposed Validation

1. Observe target learners using the pre-read, drill, and case flow without assistance.
2. Check whether learners can explain the reasoning behind their answers, not only finish the activities.
3. Track activity completion and return to practice as diagnostic signals.
4. Gather learner feedback and inspect missed-answer patterns before expanding the curriculum.

These are proposed research and measurement steps, not results already collected.

## Project Links

- [Source code and local setup](https://github.com/kiranskk2797/progylls)
- [Prototype README](https://github.com/kiranskk2797/progylls#readme)
- [Curriculum and current activity status](https://github.com/kiranskk2797/progylls/blob/main/docs/CURRICULUM.md)
- [Learning resources](https://github.com/kiranskk2797/progylls/blob/main/docs/RESOURCES.md)
