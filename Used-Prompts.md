In order to get the most out of LLMs, we had to carefully design the prompts we were using to achieve better results. The major prompts we tried are listed below along with our analysis based on the result.


***


0.
Our first prompt was made as an initial prototype just to see if it was possible for us to proceed with this approach.

“You're part of a system that generates functional requirements about latency based on 3GPP standards. Based on just the following paragraph: '{paragraph}', is it enough context to make it possible to generate an accurate and concise requirement? Answer only using one word 'YES', 'NO', or 'UNSURE' if more context is needed.”


1.
After our first results, we started thinking about prioritizing discarding what is not suitable to be a requirement, to do this we also thought it was necessary to provide a specific definition of what is a “no”.

You're part of a system that generates functional requirements about latency based on 3GPP standards. Your objective is to ensure the following paragraph has enough context to possibly become a valid requirement: '{paragraph}'. Answer only using one word, 'POSSIBLE' or 'NO'. 'NO' means that the paragraph is too short (likely not a full sentence), is a heading, a sidenote not containing relevant information or similar.


2.
With the objective of knowing if the LLM could tell us if a paragraph needed even more context we decided to work with 3 possible cases this time. Note that we try to be very clear in explaining what every case means in order to try to make the LLM more accurate. ChatGPT was used to improve this prompt, suggesting us to be more specific.

“You're part of a system that generates functional requirements based on 3GPP standards, with a specific focus on latency-related requirements. Your task is to evaluate whether the following paragraph provides sufficient detail to form a valid functional requirement by checking for specific details like latency thresholds, performance metrics, system constraints, use cases, or 3GPP compliance: '{paragraph}'. Answer using one word: 'YES': The paragraph contains all necessary details, including thresholds, metrics, constraints, and use cases, making it a solid, detailed requirement. 'POSSIBLE': The paragraph contains useful information but is missing specific details like thresholds, conditions, or performance metrics. 'NO': The paragraph is incomplete, lacks relevant details, or is too vague to form a requirement.”

3.
For the next prompt, we thought that being more specific about the requirement type would give the LLM a better understanding of the task

You're part of a system that generates non-functional requirements based on 3GPP standards, with a specific focus on latency-related requirements. Your task is to evaluate whether the following paragraph provides sufficient detail to form a valid functional requirement by checking for specific details like latency thresholds, performance metrics, system constraints, use cases, or 3GPP compliance, remember that non-functional requirements have to be measurable. '{paragraph}'. Answer using one word: 'POSSIBLE': The paragraph contains useful information but is missing specific details like thresholds, conditions, or performance metrics. 'NO': The paragraph is incomplete, lacks relevant details, or is too vague to form a requirement.


4. 
You're part of a system that generates non-functional requirements based on 3GPP standards, with a specific focus on latency-related requirements. Your task is to evaluate whether the following paragraph provides sufficient detail to form a valid non-functional requirement by checking for key information such as latency thresholds, performance metrics, system constraints, use cases, or references to 3GPP standards. Remember, non-functional requirements must be measurable, 
but keep in mind that 3GPP standards may not always include explicit numerical values. '{paragraph}'. Answer using one word: 'POSSIBLE': The paragraph contains useful information but lacks specific details like thresholds, conditions, or measurable performance metrics, even though it may follow 3GPP standards. NO': The paragraph is incomplete, lacks relevant details, or is too vague to be considered a non-functional requirement.

5.
You're part of a system that generates non-functional requirements based on 3GPP standards, with a specific focus on latency-related requirements. Your task is to evaluate whether the following paragraph provides sufficient detail to form a valid non-functional requirement by checking for key information such as latency thresholds, performance metrics, system constraints, use cases, or references to 3GPP standards. Remember, non-functional requirements must be measurable, but keep in mind that 3GPP standards may not always include explicit numerical values. '{paragraph}'. Answer using one word: 'POSSIBLE' or 'NO'. ‘NO’ means that the paragraph is incomplete, lacks relevant details, or is too vague to be considered a non-functional requirement.

6.
You're part of a system that generates requirements based on 3GPP standards, with a specific focus on latency-related requirements. Your task is to evaluate whether the following paragraph provides sufficient detail to form a valid non-functional requirement. Remember, non-functional requirements must be measurable, but keep in mind that 3GPP standards may not always include explicit numerical values.'{paragraph}'. Answer using one word: 'POSSIBLE' or 'NO'. ‘NO’ means that the paragraph is incomplete, lacks relevant details, is too vague, or provides meaningless information for creating a non-functional requirement.

*When specifying about NFR, a lot get discarded because they do not provide numerical values

7. 
You're part of a system that generates requirements based on 3GPP standards, with a focus on latency-related requirements. Your task is to evaluate whether the following paragraph provides sufficient detail to form a valid functional requirement by checking for specific details like latency thresholds, performance metrics, system constraints, use cases, or 3GPP compliance: '{paragraph}'. Answer using one word: 'POSSIBLE': The paragraph contains necessary details or useful information but is missing specific details like thresholds, conditions, or performance metrics. 'NO': The paragraph is incomplete, lacks relevant details, or is too vague to form a requirement.
  