A few high-level design considerations are worth to mention.

1. Single script for all environments
Script should be created on service level, not on environment level. Creating a script contains all resources of the service for all environments. A single script for all environments removes the burden of sync works and minimize the work of syncing between different environments and the potential difference between infrastructure code and actual resources. You may argue that. The fact of lacking native conditional expression support, the single script is a challenge. You can find some tricks from Wiki [tricks](https://github.com/pingdong/newmoon.infrastructure/wiki/Terraform:-Tricks)

2. Self-autonomous
The script should be self-autonomous and depends on input variables as less as possible. If you follow this principle, you can develop and test infrastructure scripts locally without waiting in the building queue. Developing infrastructure codes without pipeline increases not only the productivity but also confidence. In long term operation, the readability of pipeline and infrastructure scripts are improved either. Another benefit may be neglected. Decoupling pipeline and infrastructure also guarantee the portability of infrastructure codes. 

3. Fan-in and Fan-out
The main TF script should be fan-out and fan-in for module scripts. The main TF scripts focus on aggregating resources and passing required details arounds.

