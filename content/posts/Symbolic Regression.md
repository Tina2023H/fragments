+++
date = '2026-12-04T12:27:40+01:00'
draft = false
title = 'Symbolic Regression'
+++
# Symbolic Regression
If you haven't hear about symbolic regression(SR). In this blog, you will learn something about it. SR is a method to find the underlying mathematical expressions of observed data. It has been widely used in chemistry, physical , biology etc.

In the literature, there are a bunch of studies about SR. The core idea is viewing SR as a combination and optimization process. It typically contains two stages. The first stage is to find the skeleton of the expression, this can be random or without prior. Secondly, optimize the constants within the expression based on the goodness. The goodness is how close the expression can fit the data. Thus, mean square error or relative L2 error is usually used as the fitness metric.


## Solve PDE
SR has been used in solving PDE, it is very natural, changing the input from (x ,t) to (y', t), making SR available to solve PDE. The corresponding studies are : DSO and 
SSDE. SSDE is using the same framework as DSO, but changing the input and fitness function(i.e. the reward).

Among those studies, SIGS is one of the special one. As it converts the discrete combination search process into a continuous hidden space search, which reduces the computational overhead. They embed atoms and construct the solution using Grammar Variational Autoencoders. And optimize the constants  of the expression in a separate stage. Instead of solving PDEs with known solutions, SIGS also can find the approximations solutions of unknown solutions.
However, the high accuracy is very close the predefined ansatz, which need human experts. Recent study address this issue by leveraging the mathematical knowledge of LLM. LADS , instead of using human labors, they used LLM to automatically generate the ansatz with a verification process. LADS outperformed SIGS in distribution data task.

In summary, there are a lot of efforts in this area, and I think more and more will benefit the engineering application and scientific usage.

## References
DSO:Petersen B K, Landajuela M, Mundhenk T N, et al. Deep symbolic regression: Recovering mathematical expressions from data via risk-seeking policy gradients[J]. arXiv preprint arXiv:1912.04871, 2019. 

SSDE: Wei S, Li Y, Yu L, et al. Closed-form solutions: A new perspective on solving differential equations[J]. arXiv preprint arXiv:2405.14620, 2024.


SIGS:Oikonomou O, Lingsch L, Grund D, et al. Neuro-symbolic AI for analytical solutions of differential equations[J]. arXiv preprint arXiv:2502.01476, 2025.

LADS :Song S K, Jeong J, Lee J Y. LADS: LLM-guided Ansatz Discovery for Symbolic PDE Solutions[J]. 
