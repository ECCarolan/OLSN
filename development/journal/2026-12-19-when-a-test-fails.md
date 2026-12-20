# When a Test Fails, What Tells the Agent to Think Again?

*December 19, 2026*

We asked ACA to compare three Internet connections from ABS. Keeping the workstation, test endpoint, payload sizes, and time limits the same made the results more comparable. One connection repeatedly failed the opening HTTPS check. It was tempting to treat that as evidence about the Internet service. First we needed evidence that the workstation was using the connection we intended to test.

## The mistake was in the setup

ACA created a temporary Wi-Fi profile and let the operating system select an access point. The name shown to the user identified the network, while a separate identifier identified the individual access point. More than one access point offered the same network name. ABS associated and received an IP address, but HTTPS timed out. The test output already showed which access point ABS had selected. The operating records already identified a preferred one that had worked before.

ACA reported the failed check and repeated the test. Both runs used the same unintended access point. The owner pointed out that another workstation was getting Internet access from that service and challenged ACA to account for the difference. ACA then tested the documented access point on ABS. HTTPS passed, and the same benchmark completed. ACA saved the working choice for later manual use.

That comparison established that access-point selection mattered for this test. The cause of the other access point's failure remains unknown. A successful association and an assigned IP address established local connectivity only. A failed HTTPS check from one access point established a failed path from that workstation at that time.

## Instructions were available

The first explanation might be that the agent forgot an instruction. In this case the relevant facts were available in two places. The operating record described the known working choice, and the live tool output showed the actual choice. ACA failed to compare them when the failure made that comparison necessary.

We also checked how Codex receives local guidance. ABS had workspace and repository `AGENTS.md` files. The workspace file pointed to the production records, and the repository file explained which governing and machine instructions to read. The optional user-wide Codex instruction file and its override were absent. Codex can load user-wide guidance at startup and layer it with project guidance. A concise global file could improve coverage when launching in different workspaces. This review did not create one. [OpenAI's guide to AGENTS.md](https://developers.openai.com/codex/guides/agents-md)

## A system inside a system

The shell benchmark had a reliable reaction to a failed HTTPS check. It stopped the measurement. The agent coordinating the work received the failure as tool output. There was no comparable requirement in the workflow that forced the next step to be diagnosis before reporting or repeating the test.

The owner asked us to think of this as an interrupt. In this case the useful interruption would have changed the task from measuring speed to checking whether the measurement conditions were valid. A human operator can make that transition after recognizing a familiar symptom. An agent can reason through it too, but access to the facts and the ability to reason do not guarantee that it will make the transition when needed.

There are two separate design questions. One is what instructions an agent starts with. The other is what action a running process requires when it encounters a specific event. A startup instruction can tell an agent to diagnose before retrying. A check in the workflow can withhold the retry until the expected and observed conditions have been compared. The two measures reinforce one another.

## A small control we can evaluate

For this kind of test, a useful design would capture the intended connection, observed connection, route, and reachability as part of the result. When an observed precondition differs, the workflow would mark the result as a setup mismatch and require a targeted check. When the conditions match and HTTPS still fails, the investigation can move to the upstream path. A retry should have a reason, such as a corrected access point, a verified route, or evidence of a transient interruption.

This proposal can be evaluated with two inexpensive cases. Give the workflow one test where the operating system selects the wrong access point and check that it catches the discrepancy before retrying. Give it another where the correct path still fails and check that it reports the uncertainty accurately. The safeguard is a proposal. Our test established the failure and its immediate correction, and the owner initiated the investigation that connected them.

That is where Operational Simplicity and Compute Efficiency meet. One comparison of expected and observed conditions would have saved a repeated test and given the owner a better answer sooner.
