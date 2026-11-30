# Curiosity Report: Mutation Testing with Stryker

## Why I'm curious about Mutation Testing

**My question:** 
Since learning about coverage and testing, I've been interested in looking into ways to further confirm that your tests actually cover what they're supposed to. Coverage is a great way to make sure the tests touch lines of code, but I wanted to explore whether these tests actually hit the edge cases they're supposed to.

**Why it matters to QA/DevOps:** 
This is a very important topic to QA. Testing is what confirms the code is actually ready to ship and that it doesn't take down your product in live service. Going above just writing tests, how can you know your tests are actually working correctly? Step one is that the assertions pass but what if the assertions were written incorrectly, and weren't designed to fail. They can also miss the mark on important edge cases but the coverage report still shows high.

**What the course covered vs. what I'm going beyond:** 
The coruse does great work if going over coverage and exploring the fact that it isn't everything but it is a very important factor of testing. Where I went beyond was introducing Stryker which explores your tests and makes sure edge cases are actually hit rather than only seeing if a line of code is touched by a test.

## How does Mutation Testing Work

I primarily researched Stryker through it's self published documentation, and they explain how Stryker works very simply. It's designed to make your assertions fail if they are written correctly. It will take a return statement such as:
return user.number >= 20
And create several mutations to make sure the assertions actually catch these things rather than letting them fall through the cracks.
return user.number > 20;
return user.number < 20;
return false;
return true;
So all four of these statements should fail and your tests should catch that. If the specific test fails this mutant is "killed" meaning your test responded correctly to the incorrect input. If it passes through without detection it survived and you need to modify your tests.

This site taught me the basis of mutation testing and why it's needed. It goes above and beyond your coverage to evaluate if your tests catch multiple mutations

[StrykerDocumentation](https://stryker-mutator.io/docs/)

## What is the Current State of mutation Testing

Mutation Testing has experience a resurgence recently due to the reliance on AI testing which is commonplace in the industry. Oftentimes AI writes shallow tests that make the coverage standings look great but don't account for certain important edge cases especially in massive projects. Mutation testing is used as an additional layer of protection often in the industry to confirm that not only does the test hit a line of code but that it is actually verified. 
[ThoughtWorksTechRadar](https://www.thoughtworks.com/radar/techniques/mutation-testing)

Massive companies such as  Facebook use Mutation testing today because it's worth far outweighs its overhead. Facebook has even worked on LLMs to incorporate mutation testing with the already available automated testing. They built a system called ACH and applied it across 7 meta platforms. It allows engineers to take this LLM and create better tests by describing the faults they care about. Rather than just code coverage it creates tests the developers actually need for the massive infastructure.
[MetaSource](http://engineering.fb.com/2025/02/05/security/revolutionizing-software-testing-llm-powered-bug-catchers-meta-ach/)

## Experiment

### Setup

I built a small RPG-themed project (`game.js`) with six functions and a deliberately weak test suite.

- Node: `v24.14.0`
- Jest: `30.5.2`
- Stryker: `10.1.1`

The project was simply made to more easily learn about the different kinds of mutations without other factors slipping in. The test suite covered 100% of the lines in the code so it must be ready to send.

![Coverage](reportImages/CoverageV1.png)

Learning through this course prevented me from that line of thinking and so I turned to Stryker. Running the command I found that the Stryker score was only 72.92% followed with my code and several spots I could see that weren't adaquately tested. 

![VersionOneStryker](reportImages/CuriosityReportV1.png)

I went through each one step by step creating edge cases tests to better catch different input. It was interesting to see what needed more testing, and wasn't necissarily the first places I would check. So it was a very helpful tool to point me in the right direction. By the end the score was 97.92%.

![VersionTwoStryker](reportImages/CuriosityReportV2.png)

## How experimentation helped me understand Stryker
I created a small experiment project to help me work with Stryker. In version one the test coverage hit 100% but Stryker scored it with a 72.92% because it missed several edge cases, meaning the mutations survived. Stryker then creates a helpful HTML report that goes through every line of your code showing what needs more testing which was very helpful. I was able add more tests covering the same line of code as edge cases. By the end the Stryker score was 97.92 because much like coverage some cases don't need extra tests. In this case it was the biggest limitation I found. It's called equivalent test cases. An example of this is '<=' compared to '<', it will treat it as needing the lesser than even though it is encompassed in <= meaning you don't actually need it.

### Reproduction path

```bash

git clone https://github.com/kinggreyson/CuriosityReportExperiment.git
cd experiment
git checkout 11fa8e0
npm install
npx stryker run
git checkout 10c1a47
npx stryker run
```

## What I learned 

I am excited to implement mutation testing into more of my projects. I was surprised by how helpful it was in creating tests that actually were useful. It really shows quality over quantity, in making sure that your code is actually covered. It's also helpful for keeping that tester mindset, because it leads you to bugs that could very well seep into the code base over time. To me Stryker acts as another guidance tool, not necissarily the end all be all but another way to be more confident in your testing. 

## References

[StrykerDocumentation](https://stryker-mutator.io/docs/)
[TechRadar](https://www.thoughtworks.com/radar/techniques/mutation-testing)
[MetaSource](http://engineering.fb.com/2025/02/05/security/revolutionizing-software-testing-llm-powered-bug-catchers-meta-ach/)