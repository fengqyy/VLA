# Do As ICan, Not As I Say:Grounding Language in Robotic Affordances
> **《做我所能，而非听我所说：将语言建立在机器人可供性之上》**  
> Grounding：指把抽象语言符号与现实感知、动作对应起来  
> Robotic Affordances：机器人可供性（机器人能够执行、具备可行性的动作能力）  

## Abstract
Large language models can encode a wealth of semantic knowledge
about the world. Such knowledge could be extremely useful to robots aiming to actupon
high-level, temporally extended instructions expressed in natural language.
However, a significant weakness of language models is that they lack real-world
experience, which makes it difficult to leverage them for decision making within
a given embodiment. For example, asking a language model to describe how to
clean a spill might result in a reasonable narrative, but it may not be applicable to
a particular agent, such as a robot, that needs to perform this task in a particular
environment.   
>
>
We propose to provide real-world grounding by means of pretrained
skills, which are used to constrain the model to propose natural language actions
that are both feasible and contextually appropriate. The robot can act as the lan
guage model’s “hands and eyes,” while the language model supplies high-level
semantic knowledge about the task. We show how low-level skills can be com
bined with large language models so that the language model provides high-level
knowledge about the procedures for performing complex and temporally extended
instructions, while value functions associated with these skills provide the ground
ing necessary to connect this knowledge to a particular physical environment. We
evaluate our method on a number of real-world robotic tasks, where we show
the need for real-world grounding and that this approach is capable of complet
ing long-horizon, abstract, natural language instructions on a mobile manipulator.
The project’s website, the video, and open sourced code in a tabletop domain can
be found at say-can.github.io.

>
>
>