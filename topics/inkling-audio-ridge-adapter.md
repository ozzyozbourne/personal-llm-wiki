# Audio inputs for frozen Inkling 2 Mini

Jackie reports fitting a closed-form ridge regression map from frozen audio encoder outputs into layer 5 of a frozen Inkling 2 Mini. The experiment fits an adapter without updating the language model or using question-answer labels. Four placeholder tokens just before the recurrent loop worked better than a single token or post-loop injection in the reported tests.

Splitting audio into two time-ordered chunks yielded 92.5% accuracy on a reported ordering task. A separate demonstration fit a map on 343 spoken sentences using a frozen Whisper encoder and reported correct free-form answers on about half of held-out spoken questions, versus zero on controls. These are results reported in the thread.

[Original experiment thread](https://x.com/latakian_/status/2127635696760271007)
