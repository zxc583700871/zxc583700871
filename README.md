# Zhiyi Zhang

I build small software tools and checks for data jobs and networked applications.

## A runnable example

[Whole-run evidence pack](https://github.com/zxc583700871/whole-run-evidence-pack) shows why a successful exit and a saved file do not always mean the job finished.

One Node.js process saves a checkpoint after 3 of 6 fictional rows. Another reads all 6. Both exit successfully. A separate check keeps the partial run incomplete and marks only the second run complete. Output quality is checked separately.

The repository includes the producer, checker, pinned dependencies and replay commands. Its recorded Windows run passed 20 test cases, including nested cases. Linux and macOS were not independently tested. This is a personal project with fictional data, not a client case study.

- [Source and replay steps](https://github.com/zxc583700871/whole-run-evidence-pack#readme)
- [Published work sample](https://contra.com/p/rFe2gNOW-whole-run-completion-checks-for-nodejs-batch-jobs)

## Current development

Native C# and C++ network clients, with Java, Python and Go server components. The current commercial versions are Windows early previews with selected checks. Unreal Engine and Unity IL2CPP acceptance remain unfinished.

[Software tools and their current requirements](https://zhangster573.gumroad.com/) — my commercial downloads. Their product pages describe what is included and what was tested.

For paid work, the inputs, deliverables, acceptance checks, price and timing must be agreed before work starts. Please keep credentials and real customer records out of public issues.
