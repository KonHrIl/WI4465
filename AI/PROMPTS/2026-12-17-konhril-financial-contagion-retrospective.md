# Retrospective prompt record: financial contagion project

- **Date:** Historical work occurred before 2026-12-17; exact dates are unknown. Retrospective prepared 2026-12-17.
- **Student(s):** Three group members; names withheld from the repository under the setup guide's privacy rule. Which student sent each prompt is unknown.
- **AI tool and interface:** GitHub Copilot CLI.
- **Visible model name, if shown:** GitHub Copilot Auto mode; the concrete model is selected dynamically. The underlying model used for the historical prompts is unknown and cannot be attributed to one specific model.
- **Branch:** Historical branch is unknown. The `KonHrIl/WI4465` remote was empty at initial review. It now has a public `main` branch with two blank files; the local clone predates that commit.
- **Purpose:** Explore mathematical and computational models of default cascades in financial/interbank networks, including Monte Carlo studies, regression/Wald analyses, bootstrap work, plots, and report drafting.
- **Files or sources provided to the AI:** Exact historical inputs by session are unknown. This record was based on the 83-prompt transcript in the downloaded local project archive at `docs/user_prompts.txt`, the archive's README and mathematical notes, and the retained conversation summary. The local archive is distinct from the empty WI4465 remote.

**Retrospective note:** The historical prompt transcript below was copied from the local archive. Its source labels it as one Copilot session; whether the 83 prompts span multiple sessions is unknown. The transcript is preserved as found, apart from this record's added metadata and retrospective sections.

## Initial prompt and substantive follow-ups

The initial prompt is item 01. Items 02–83 are the substantive follow-ups from the supplied local transcript.

01. Replace the equal-sized bank system with i.i.d. Pareto-distributed interbank asset sizes A_v ~ Pareto(A_min, beta) and draw each bank's fraction of reserves invested in other banks' capital as phi_v ~ Triangular(a,c,b), so that under the creditor-proportional equal-split convention the claim on edge u -> v carries phi_v R_v / j_v. Replace the count threshold tau(j)=floor(theta*j)+1 with the loss condition R_v(1-m*phi_v/j_v) < 0.01 A_v, which is equivalent to the vertex-specific count threshold tau_v=floor((j_v/phi_v)(1-0.01/theta_v))+1 with tau_v=infinity when phi_v=0 and tau_v<=0 meaning initial insolvency, using exact rational arithmetic for the 1/100 comparison. You must state explicitly how reserves R_v relate to A_v (constant ratio, fixed absolute reserves, a drawn capital-ratio distribution, or a separate Pareto tail), because a constant ratio makes Pareto size cancel from the failure rule, and you must also state whether phi_v is independent of or correlated with (j_v,k_v,A_v). Derive the vulnerability probabilities nu_jk=P(tau_v<=1 | j,k) from the triangular CDF, the offspring pgf F(s)=sum_{j,k} p_hat_jk[(1-nu_jk)+nu_jk*s^k], the reproduction mean R=F'(1), the critical surface in (alpha,beta,a,c,b,theta), extinction q=F(q), seed survival 1-(q^2+q^8)/2, and the subcritical expected default count 1+z*r/(1-R), and report whether the report's decreasing-R-in-alpha conclusion survives or reverses when nu_8>0. Reprove the least-closure and complete-default characterization with vertex-specific tau_v, adapt or refute the ring counterexample under the 1% floor, and re-run the near-critical study over the enlarged parameter space with fresh independent graph-and-seed observations, exact rational thresholds, and the five-percent large-cascade cutoff. Keep the ideal branching approximation, the exact fixed-network closure, and the random graph-and-seed distribution separate throughout, and flag explicitly that the count-threshold equivalence fails if you instead adopt a borrower-determined exposure rule.

02. run again and upload findings

03. make charts like the existing ones but with capitalization in the y-axis

04. make a separate filegroup. Plot the surviving and dying banks in a stacked bar-chart by size and number

05. I also wanted a check for different-sized banks, to see if the smaller or larger ones from the pareto distribution live

06. try the perturbation not removing one, but 5 random banks

07. return a scatter chart of the intial and end reserve percentages on the y-axis and the bank overall capital on the x-axis

08. Have them all start at 12% and go bankrupt at 1.5%, 40% of the assets being held by other banks, proportionally distributed by the other banks' assets

09. try one bankruptcy then

10. it's not typically the case that one bankruptcy collapses the banking system. What may be wrong in these assumptions?

11. Assume normally distributed recovery centered around 80% with std 5%

12. what if the recovery is paid in four parts spanning 3 months?

13. next up, write me in a document next to this a short description of what the method thus. additionally, try simulating with the share of the two-eight/eight-two connections being 10, 20, 40 and 80 percent, respectively. save those as separate gifs and files as you previously did.

14. now let's try something else. from now on, all components will have as many exits as entries (alpha is 1). That said, we vary the share of 2-2 connections with values 10, 20, 30, 40, 50, 60, 70, 80 and 90 percent to see how propagation occurs. Compile a table and gifs, as previously done

15. run a Monte Carlo on each of those percentages with 200 runs per model

16. what is the pareto parameter of the capital btw

17. how do you write it as Par()

18. Now, in a simplified model, make it so that all connections are of degree d (both in and out). Drop the Pareto sizing. Run another monte carlo for this system, but with 10, 100, 500 and 1000 banks and varrying d to be 2,4,6,8,10

19. can you compile a table of your findings as well

20. now do the same with n from 50 to 1000, in intervals of 50. Plot the percentages in a curve with n as the x-axis, percentage of total collapses (or large cascades on the other chart) and four different coloured lines for each d.

21. change complete collapse to just losing 50% of the banks

22. great, now we can forget the d=2 case. Now set m=floor(sqrt(n)/d*lambda), where m is the number of initial failures, n is the number of banks, d is the degree of the graphs. For all previously observed cases of n<301, set the initial lambda at 26 and bounds 1 and 51. Run an algorithm and have lambda be binary-searched until the probablity of a 50% collapse at the given n falls in the range 15-20. plot the new probability plots and the respective lambdas for each n and d

23. now do the same  with equal bank capitalisation

24. Then extend to n up to 1000 and also do d=20 and d=50; plot the m_design over n for all the different d-values; on another diagram, plot the m_design value as a fraction of n with n for the different d-values

25. update the plots with whatever you currently have

26. ok continue

27. Actually, just do the things up to d=10 for now

28. or, rather, just do it all up to 500.

29. give me the lambda table as well

30. sorry I meant lamnda plotting and risk plotting

31. it seemed as though something went wrong with the d=20 simulation. Perform its lambda re-scaling binomial search with a higher bound (500)

32. once you're done, add it to the m-diagrams

33. great, now do d=50

34. now that you have d=50, add it to the other plot

35. add d=20 as well

36. can you draw the fit on the 15-20% expectation without the CIs and with the axis from 0 to 30%?

37. now plot the asymptotic (average of last 5) values of m/n as y-axis and the respective d as x-axis

38. do you have any reasonable explanation why 6 is lower than 4?

39. do d=5 and d=7 as well; add them to all plots in that report file

40. in general, would this be expeted to act like a square root or a log function?

41. m's share was generally independent of n though

42. could you then run the same sim that we currently have for d=150 (for n<=500) and add it to all respective plots?

43. Correction: d=150 only makes sense for n from 200 to 500

44. now im back. did the run get completed_

45. rather, how far along are the simulations?

46. If it's complete up to n=400, just output it here and add it to the plots

47. make the scale linear, not logarithmic

48. not taking into account the values at d=4 and d=7, plot and find a fit on the asymptotic fraction by degree for a*sqrt(d)+b

49. try a*(d+b)+c

50. sorry a*sqrt(d+b)+c

51. remove 5 as a data point as well

52. actually, try any root of n up to 5th

53. is it within the CI?

54. what function would look appropriate for this type of diagram?

55. the log-scale did not look very linear either...

56. if we ignored d=6 and only worked with the other 4 points, what would have happened on the sqrt fits?

57. try no d=6 and using any shifted root up to fifth root

58. examine statistical significance on all of those through a wald test; once done, perform the same but without d=8 and with 6 and 7 and do a wald test. Report significant fits

59. depict the fifth root option with 6,7,10,20,50 and 150 on the plot

60. try a tenth, twentieth and so on root with significance testing

61. also test the wald p for 6th, 8th, 9th roots and plot their holm p-values with all the previous ones you found

62. but thats not correct, you just showed me a different holm-adjusted p-value for the cases of 7, 10,15 and 25

63. nono, I want each one tested separately, not together

64. show it as a %

65. additionally, show the plot with the available data points

66. but 7th root has a lower p-value; show it instead

67. what regularization would be appropiate here?

68. try that regularization as well; see how the p-values change for each root

69. how is it even possible that the regularization lowered p-values?

70. try a reg param of 0.1

71. do a plot of the p-values as well, after reg with 0.1 and unregged

72. no, apply the delta to the power

73. elastic net should be on the size of a, not on the power of shift. Try with alpha = 0.1, 0.5 and 1. Re-plot.

74. show me the python file that did the monte carlo stuff

75. what would be a way to do the extensions of new d-values faster without dropping the MC?

76. give me the latex code of what has just been written and compile it into a small pdf, using the charts shown: specify how many runs were necessary broadly, what the methodology was, that the m/n ratio was constant at a given d;

77. you shouldve included the m/n vs n graph to show the independence of m/n of n

78. include 4 plots that were generated for separate sub-chapters;
by the way, what is meant by 20000 replicates?

79. Write the pdf as a 4-5 page and use the plotted regged and unregged fits on the m/n - d charts. explain what they mean for the relations and default cascade likelihoods.

80. run the calibrated shock method.py file

81. based on the 10000 simulation group, create latex for an ai appendix

82. I wanted a smaller appendix not just on this, but also on the 10k Monte Carlo simulations, ignoring lambda

83. compile a new txt file with all prompts asked of you

## Additional prompts for this retrospective

These later prompts concern recovering and recording the historical AI use:

1. “write me a txt file of all the prompts written up to now.”
2. “upload this prompting to git”
3. The user's audit request:

   ```text
   Goal: Prepare our AI-use records so we can publish them for the course.

   Context: Read AGENTS.md, AI/PROJECT.md, AI/STATUS.md, AI/AI_USE_SUMMARY.md,
   AI/PROMPTS/README.md and AI/PROMPTS/TEMPLATE.md, then any other AI/ records
   relevant to this task.

   Our plan: Record each substantial AI session in AI/PROMPTS/, complete the
   final summary, review everything, then commit and push in GitHub Desktop.

   What we used AI for: [list each session: date, student, tool, model, what you
   asked, what you kept or rejected, how you checked it]

   First, without editing:
   1. Report the repository, branch and uncommitted changes.
   2. List missing or incomplete records.
   3. Check for passwords, API keys, personal data or restricted material.
   4. Ask us about anything you cannot verify.

   After we approve:
   - Create the missing prompt records from the template. Mark any written
     after the session as retrospective.
   - Draft AI/AI_USE_SUMMARY.md.
   - Propose updates to other AI/ records where needed.

   Constraints: Do not invent prompts, dates, checks or decisions. Write
   "unknown" where we have not told you. Do not change earlier prompt records
   or the report. Do not create or switch branches, commit, push, merge or open
   a pull request.

   Done when: Every session we listed has a record, the summary is complete or
   its gaps are marked, and you have listed the files to commit and the
   remaining GitHub Desktop steps.
   ```
4. “i need you to look for the .md file in downloads, most recent .zip”
5. “nonono, not vulomkiir, i need you to write up the stuff on the konhril account for the banking project. This has nothing to do with mdo. MDO is an aerospace course, this is advanced topics in probability”
6. `https://github.com/KonHrIl/WI4465`

The students later supplied three group-member names, historical dates “before 17.12.2026”, and that they used “various monte carlo mehtods, regressions and Wald test, bootstrap Monte Carlo” and checked by “inspection”. Names are intentionally omitted from this repository under the setup guide's privacy rule. These details are recorded as student-provided; per-session mapping is unknown.

## What the AI contributed

The prompt transcript establishes what the AI was asked to do, but does not by itself establish which outputs were retained. The retained conversation summary describes code and simulation assistance, plot and table generation, regression fits with Wald tests, a bootstrap analysis, and report/appendix drafting. Specific accepted outputs and historical file diffs cannot be reconstructed fully from the available record.

The local archive contains `src/financial_contagion/`, `results/`, `report/`, and `docs/`; their presence is verified, but their exact authorship and per-session changes are unknown. A separate retained summary identifies `calibrated_shock_method.py` and saved sweep outputs; exact links from those outputs to commits are unavailable.

## Student decision

- **Outcome:** Still under review.
- **What the students decided or changed:** The prompt sequence shows student-directed changes to model assumptions, cascade thresholds, degree ranges, and requested fits. Which individual AI suggestions or outputs were ultimately kept or rejected is unknown.

## Verification

The students report that the work was checked by inspection and involved Monte Carlo methods, regressions, Wald tests, and bootstrap Monte Carlo. The precise verification for each claim or artifact, including test logs and independent checks, is unknown. The current retrospective was checked against the local 83-prompt transcript, project README and mathematical notes, and the available conversation summary; no Monte Carlo simulations were run for this record.

## Resulting work

- **Related record IDs:** None assigned yet.
- **Files changed in historical sessions:** Unknown. The local source archive lists code under `src/financial_contagion/`, outputs under `results/`, and the report under `report/`; exact historical diffs are unavailable.
- **Related earlier commit or pull request:** Unknown.
- **Remaining uncertainty:** Exact session count and dates, model identity, student-to-prompt mapping, final accepted/rejected outputs, historical branches/commits, and the completeness of the archived prompt transcript.

## Later corrections or addenda

Prepared retrospectively on 2026-12-17 from an archived prompt transcript and available session summary. The current public remote contains only a blank prompt file and a blank root `text.txt`; no names or other record content were observed there. This record is a draft for student review; update it only with verifiable corrections or details.
