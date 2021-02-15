The cloud has brought big changes in the aspects of software building. Earlier, the software was written for the available hardware. Nowadays, if the software doesn’t meet the performance level, the server is upgraded. The upgrade route seems to work well. But it comes at a cost. It’s the cost of running the software. Earlier, server procurement was the responsibility of the Ops guys. And cost management was part of their job. The procurement is now driven by the Dev guys. But cost management is not their responsibility yet. In a sense, it is a power without responsibility.

To explain it better, let me tell you a story. A company budgeted a small team to build a product. The product was built using all the fashionable technologies. During production, the performance was found to be wanting. The software team suggested upgrading the servers. The upgrade looked to solve the issue. Everyone seemed to be happy. After a few months, it was suddenly announced that the product was going to be dropped. The running cost of the software was said to be the key reason. When I came to know about it, I dug deeper into it. I realised that the new-age software was twice as costly to run as it’s predecessor. This made me more curious. So I started calculating the cost impact of all the design decisions that the team had taken earlier. The cost implication of the design decisions was significant. My calculations showed that it was possible to run the same software at a third of the cost. If the team had estimated the cost of their choices, they would have saved ~70% on the running cost. A talk with the software team revealed the following -

	- The team never thought about running cost of their software.

	- The technology choices were made based on what was in fashion.

	- The selection of technology was also influenced by its impact on the team member’s resume.

	- The default strategy of the team was - “If it’s good for the Facebooks and Twitters of the world, 
          it must be good for us”.

I have seen many projects go the same way. I am yet to see a project where cost estimation was done.

I propose that cost estimation be made an integral part of the software design process. A simple way to do this is to conduct benchmarking of the selected technology stack. The test team should do this benchmarking. The benchmarking will throw up the likely hardware needs of the technology stack. The running cost of such hardware could now be estimated. This cost must be put as part of the architecture document.

Such a practice would make the developers responsible for their technology choices. For people in higher pay-grades, it would help understand the cost weight of the software.

To implement this idea you must -

	- ask your developers to estimate the running cost of the software

	- ask them to write down the costing details in the architecture document

	- prepare your test team for the responsibility of benchmarking

	- make the developers responsible for their estimate

P.S. The running cost of the software may not be important for companies with deep pocket. But for majority of companies, it is important.