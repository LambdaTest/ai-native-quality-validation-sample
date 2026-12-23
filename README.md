# Validate GitHub PRs with Kane CLI on TestMu AI (Formerly LambdaTest)



<p align="center">

  <a href="https://www.testmuai.com/"><img src="https://img.shields.io/badge/MADE%20BY%20TestMu%20AI-000000.svg?style=for-the-badge&labelColor=000" alt="Made by TestMu AI"></a>

  <a href="https://community.testmuai.com/"><img src="https://img.shields.io/badge/Join%20the%20community-blueviolet.svg?style=for-the-badge&labelColor=000000" alt="Community"></a>

</p>



## Getting Started



[TestMu AI](https://www.testmuai.com/) (Formerly LambdaTest) is the world's first full-stack AI Agentic Quality Engineering platform that empowers teams to test intelligently, smarter, and ship faster. Built for scale, it offers a full-stack testing cloud with 10K+ real devices and 3,000+ browsers. With AI-native test management, MCP servers, and agent-based automation, TestMu AI supports Selenium, Appium, Playwright, and all major frameworks.



With TestMu AI (Formerly LambdaTest), you can validate GitHub pull requests by commenting `@kane-cli` on them.



- [Sign up on TestMu AI](https://www.testmuai.com/register/) (Formerly LambdaTest).

- Follow the [TestMu AI Documentation](https://www.testmuai.com/support/docs/) for the full setup walkthrough.



### Prerequisites



1. **Node.js** (v20.19+ or v22.12+) and **npm** or **yarn**.

2. **Git** installed.

3. A TestMu AI account — sign up here.

4. The [TestMu AI Cloud GitHub App](https://github.com/apps/testmu-ai-cloud) installed on your forked repository.

5. GitHub Actions enabled on your fork.

6. A Test Manager project with [designed tests](https://www.testmuai.com/support/docs/kane-cli-assurance-design/), committed to `.testmuai/tests/` in your fork.



### Setup



Fork and clone the repository:



```bash

git clone https://github.com/LambdaTest/ai-native-quality-validation-sample

cd ai-native-quality-validation-sample

```



Install dependencies:



```bash

cd frontend

npm install --legacy-peer-deps

```



Link your Test Manager project to your fork and merge the setup pull request that the app opens. See the [setup guide](https://www.testmuai.com/support/docs/github-app-integration/) for the steps, and [INSTALLATION.md](./INSTALLATION.md#connect-your-fork) for the app settings to use with this sample.




### Run tests



1. Create a feature branch in your fork, make changes, and open a pull request targeting your fork's `main` branch.

2. Comment `@kane-cli does this break booking?` on your pull request.

3. Kane CLI will run the tests your change affects and post results on the PR.


   
#### Other things you can ask
 
```text
# Run only the tests that failed last time
@kane-cli rerun the failed ones
 
# Find out why a test failed
@kane-cli why did "<test name>" fail?
 
# List everything you can ask
@kane-cli help
```
 
Refer to the [GitHub App Integration guide](https://www.testmuai.com/support/docs/github-app-integration/) for the complete list of supported requests.



## Contributions



Contributions are welcome. Open an issue to discuss your idea before submitting a pull request. When reporting bugs, include your Node.js version, OS, and npm version.



## TestMu AI (Formerly LambdaTest) Community



Connect with testers and developers in the [TestMu AI Community](https://community.testmuai.com/). Ask questions, share what you are building, and discuss best practices in test automation and DevOps.

  

## TestMu AI (Formerly LambdaTest) Certifications



Earn free [TestMu AI Certifications](https://www.testmuai.com/certifications/) for testers, developers, and QA engineers. Validate your skills in Selenium, Cypress, Playwright, Appium, Espresso and more. Industry-recognized, shareable on LinkedIn, and built by practitioners, not marketers.



## Learning Resources by TestMu AI (Formerly LambdaTest)



Learn modern testing through tutorials, guides, videos, and weekly updates:



* [TestMu AI Blog](https://www.testmuai.com/blog/)

* [TestMu AI Learning Hub](https://www.testmuai.com/learning-hub/)

* [TestMu AI on YouTube](https://www.youtube.com/@TestMuAI)

* [TestMu AI Newsletter](https://www.testmuai.com/newsletter/)

  

## LambdaTest is Now TestMu AI



On **January 12, 2026**, [LambdaTest evolved to TestMu AI](https://www.testmuai.com/lambdatest-is-now-testmuai/), the world's first fully autonomous **Agentic AI Quality Engineering Platform**.



Same team. Same infrastructure. Same customer accounts. All existing LambdaTest logins, scripts, capabilities, and integrations continue to work without change.



ð Find the new home for [LambdaTest](https://www.testmuai.com).



### How LambdaTest Evolved into TestMu AI



In 2017, we launched LambdaTest with a simple mission: make testing fast, reliable, and accessible. As LambdaTest grew, we expanded into Test Intelligence, Visual Regression Testing, Accessibility Testing, API Testing, and Performance Testing, covering the full depth of the testing lifecycle.



As software development entered the AI era, testing had to evolve, too. We rebuilt the architecture to be AI-native from the ground up, with autonomous agents that **plan, author, execute, analyze, and optimize tests** while keeping humans in the loop. The platform integrates with your repos, CI, IDEs, and terminals, continuously learning from every code change and development signal.



That evolution earned a new name: **TestMu AI**, built for an AI-first future of quality engineering. TestMu is not a new name for us. It is the name of our annual community conference, which has brought together 100,000+ quality engineers to discuss how AI would reshape testing, long before that became an industry norm. 



What started as a high-performance cloud testing platform has transformed into an AI-native, multi-agent system powering a connected, end-to-end quality layer. That evolution defined a new identity: LambdaTest evolved into TestMu AI, built for an AI-first future of quality engineering.



## Support



Got a question? Email [support@testmuai.com](mailto:support@testmuai.com) or chat with us 24x7 from our chat portal.

