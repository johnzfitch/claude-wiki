---
title: "Sampling Responses from Claude Beyond the Max Tokens Limit"
source_url: https://github.com/anthropics/claude-cookbooks/blob/main/misc/sampling_past_max_tokens.ipynb
description: "Generate longer responses beyond max_tokens limit using prefill technique with message continuation."
published: 2024-05-08
---

# Sampling Responses from Claude Beyond the Max Tokens Limit

> **Model note:** this notebook uses `claude-haiku-4-5`, a legacy model, because assistant-message prefill (the continuation technique shown below) is only accepted on Claude Haiku 4.5. All current models (Claude Opus 5.5, Claude Sonnet 5.5, Claude Fable 5.1, and Claude Haiku 5.5) return a 400 for a request that ends with an assistant message. Current models also accept much larger `max_tokens` values (up to 128K output tokens; see the [models overview](../../api-guides/models/overview.md)), so a single request usually suffices. If a response is still cut off on a current model, continue with a new user turn such as "Continue exactly where you left off." rather than an assistant prefill.

This notebook illustrates how to get Claude to give responses longer than the `max_tokens` limit of a single request by using a prefill with the content of the previous message.

```python
%%capture
%pip install anthropic
```

First, we'll set `max_tokens=4096` and prompt Claude to write something longer than that.

```python
import anthropic

# Reads ANTHROPIC_API_KEY from the environment
client = anthropic.Anthropic()
# See the model note at the top: the prefill continuation below is only accepted on the
# legacy Claude Haiku 4.5; current models, including Claude Haiku 5.5, return a 400 for it.
MODEL_NAME = "claude-haiku-4-5"

message = client.messages.create(
    model=MODEL_NAME,
    max_tokens=4096,
    messages=[
        {
            "role": "user",
            "content": """
Please write five stories. Each should be at least 1000 words. Number the words to make sure you don't lose track. Make each story about a different animal.
Put them in <story_1>, <story_2>, ... tags
""",
        },
    ],
)
```

*Output:*

```text
[TextBlock(text="<story_1>\n1. Once upon a time, in the vast expanse of the African savanna, there lived a magnificent lion named Mufasa. 2. His golden mane rippled in the warm breeze, and his piercing amber eyes commanded respect from all who laid eyes upon him. 3. Mufasa was the king of the Pride Lands, a realm teeming with diverse wildlife and lush grasslands.\n\n4. As the sun rose each morning, Mufasa would take his daily patrol, surveying his territory with a vigilant gaze. 5. He knew every inch of the Pride Lands, from the towering acacia trees to the winding rivers that sustained life. 6. His powerful roar echoed across the plains, a reminder to all that he was the undisputed ruler of this domain.\n\n7. One day, while leading his pride on a hunt, Mufasa noticed a group of hyenas lurking in the shadows. 8. These scavengers were known for their cunning and ruthlessness, and they posed a constant threat to the delicate balance of the Pride Lands. 9. With a flick of his tail, Mufasa signaled his lionesses to remain alert, ready to defend their territory at any cost.\n\n10. As the days passed, the hyenas grew bolder, encroaching upon the pride's hunting grounds and terrorizing the other animals. 11. Mufasa knew that he had to take decisive action to protect his kingdom. 12. Gathering his strength, he let out a thunderous roar that shook the very foundations of the savanna, a warning to the hyenas to stay away.\n\n13. The hyenas, sensing Mufasa's unwavering determination, retreated for a time, but they were far from defeated. 14. They hatched a devious plan to strike at the heart of the pride, targeting Mufasa's beloved son and heir, Simba. 15. In a harrowing turn of events, Simba found himself caught in a treacherous stampede orchestrated by the hyenas.\n\n16. Mufasa, risking his own life, leapt into the chaos to rescue his son. 17. With unparalleled courage and strength, he fought against the raging herd, shielding Simba from harm. 18. But in a tragic twist of fate, Mufasa was swept away by the relentless stampede, his life tragically cut short.\n\n19. Simba, devastated by the loss of his father, fled the Pride Lands, leaving the kingdom vulnerable to the machinations of the hyenas and their sinister allies. 20. Years passed, and Mufasa's legacy seemed to fade into the distant memory of the pride.\n\n21. However, Mufasa's spirit lived on, guiding Simba from the heavens above. 22. As Simba grew into a formidable lion, he recognized the importance of reclaiming his rightful place as the king of the Pride Lands. 23. With the help of his friends and the wisdom imparted by his father's spirit, Simba embarked on a perilous journey to confront the usurpers and restore balance to the kingdom.\n\n24. In an epic battle against the hyenas and their leader, Simba emerged victorious, honoring his father's memory and taking his rightful place as the new king. 25. As he stood atop Pride Rock, his mane catching the golden rays of the setting sun, Simba vowed to uphold the legacy of Mufasa, ruling with wisdom, courage, and unwavering devotion to the Circle of Life.\n\n26. From that day forward, the Pride Lands flourished under Simba's just and benevolent reign, and the spirit of Mufasa lived on, guiding future generations of lions to protect and cherish the delicate balance of nature. 27. The legend of the brave and noble Mufasa became etched into the hearts of all who called the Pride Lands their home, a testament to the enduring power of a father's love and sacrifice.\n</story_1>\n\n<story_2>\n1. Deep within the lush rainforests of the Amazon, a family of spider monkeys swung gracefully from branch to branch, their long tails providing perfect balance. 2. Among them was Chico, a mischievous and curious young monkey whose insatiable appetite for adventure often landed him in precarious situations.\n\n3. One morning, as the family foraged for succulent fruits and tender leaves, Chico's attention was drawn to a peculiar sight. 4. A group of ...

[output cut]
```

```python
print(message.stop_reason)
```

*Output:*

```text
max_tokens
```

You can see above that Claude stopped sampling because of max_tokens. And you can see below that Claude's message cuts out in the middle of the fifth story.

```python
print(message.content[0].text)
```

*Output:*

```text
<story_1>
1. Once upon a time, in the vast expanse of the African savanna, there lived a magnificent lion named Mufasa. 2. His golden mane rippled in the warm breeze, and his piercing amber eyes commanded respect from all who laid eyes upon him. 3. Mufasa was the king of the Pride Lands, a realm teeming with diverse wildlife and lush grasslands.

4. As the sun rose each morning, Mufasa would take his daily patrol, surveying his territory with a vigilant gaze. 5. He knew every inch of the Pride Lands, from the towering acacia trees to the winding rivers that sustained life. 6. His powerful roar echoed across the plains, a reminder to all that he was the undisputed ruler of this domain.

7. One day, while leading his pride on a hunt, Mufasa noticed a group of hyenas lurking in the shadows. 8. These scavengers were known for their cunning and ruthlessness, and they posed a constant threat to the delicate balance of the Pride Lands. 9. With a flick of his tail, Mufasa signaled his lionesses to remain alert, ready to defend their territory at any cost.

10. As the days passed, the hyenas grew bolder, encroaching upon the pride's hunting grounds and terrorizing the other animals. 11. Mufasa knew that he had to take decisive action to protect his kingdom. 12. Gathering his strength, he let out a thunderous roar that shook the very foundations of the savanna, a warning to the hyenas to stay away.

13. The hyenas, sensing Mufasa's unwavering determination, retreated for a time, but they were far from defeated. 14. They hatched a devious plan to strike at the heart of the pride, targeting Mufasa's beloved son and heir, Simba. 15. In a harrowing turn of events, Simba found himself caught in a treacherous stampede orchestrated by the hyenas.

16. Mufasa, risking his own life, leapt into the chaos to rescue his son. 17. With unparalleled courage and strength, he fought against the raging herd, shielding Simba from harm. 18. But in a tragic twist of fate, Mufasa was swept away by the relentless stampede, his life tragically cut short.

19. Simba, devastated by the loss of his father, fled the Pride Lands, leaving the kingdom vulnerable to the machinations of the hyenas and their sinister allies. 20. Years passed, and Mufasa's legacy seemed to fade into the distant memory of the pride.

21. However, Mufasa's spirit lived on, guiding Simba from the heavens above. 22. As Simba grew into a formidable lion, he recognized the importance of reclaiming his rightful place as the king of the Pride Lands. 23. With the help of his friends and the wisdom imparted by his father's spirit, Simba embarked on a perilous journey to confront the usurpers and restore balance to the kingdom.

24. In an epic battle against the hyenas and their leader, Simba emerged victorious, honoring his father's memory and taking his rightful place as the new king. 25. As he stood atop Pride Rock, his mane catching the golden rays of the setting sun, Simba vowed to uphold the legacy of Mufasa, ruling with wisdom, courage, and unwavering devotion to the Circle of Life.

26. From that day forward, the Pride Lands flourished under Simba's just and benevolent reign, and the spirit of Mufasa lived on, guiding future generations of lions to protect and cherish the delicate balance of nature. 27. The legend of the brave and noble Mufasa became etched into the hearts of all who called the Pride Lands their home, a testament to the enduring power of a father's love and sacrifice.
</story_1>

<story_2>
1. Deep within the lush rainforests of the Amazon, a family of spider monkeys swung gracefully from branch to branch, their long tails providing perfect balance. 2. Among them was Chico, a mischievous and curious young monkey whose insatiable appetite for adventure often landed him in precarious situations.

[95 more lines]
```

Solution? We put the partially completed response, which was cut off in its prime, in an Assistant message to Claude, who then continues sampling and completes the story. You can see that Claude seamlessly picks up in mid-sentence.

```python
message2 = client.messages.create(
    model=MODEL_NAME,
    max_tokens=4096,
    messages=[
        {
            "role": "user",
            "content": """
Please write five stories. Each should be at least 1000 words. Number the words to make sure you don't lose track. Make each story about a different animal.
Put them in <story_1>, <story_2>, ... tags
""",
        },
        {
            "role": "assistant",
            "content": message.content[0].text,  # The text of Claude's partially completed message.
        },
    ],
)
print(message2.content[0].text)
```

*Output:*

```text
 to disperse in a whirlwind of vibrant colors.

11. Zico, enthralled by the spectacle, followed the macaws deeper into the heart of the rainforest, weaving through the intricate maze of vines and branches. 12. His family's calls for him to return faded into the distance, lost in the symphony of the jungle.

13. For hours, Zico trailed the macaws, his nimble form navigating the treacherous terrain with ease. 14. The macaws, sensing a potential threat, led him on a winding path, their flight seemingly effortless.

15. As dusk fell, Zico found himself utterly lost, surrounded by unfamiliar sights and sounds. 16. The calls of his family had long faded, replaced by the eerie hoots of owls and the rustling of unseen creatures lurking in the shadows.

17. Exhausted and disoriented, Zico alighted on a sturdy branch, his eyes wide with fear. 18. The night passed slowly, every rustle of leaves sending shivers down his spine.

19. As the first rays of dawn filtered through the canopy, Zico realized the gravity of his situation – he was alone, far from the safety of his family's nest.

20. Mustering his courage, Zico took to the air once more, his keen eyes scanning the landscape for familiar landmarks. 21. However, the rainforest proved to be a treacherous labyrinth, each path seeming to lead him further astray.

22. Days turned into weeks, and Zico's once-vibrant feathers grew dull and matted. 23. He learned to forage for sustenance, relying on his sharp senses and agility to survive in the unforgiving wilderness.

24. Just when all hope seemed lost, Zico's keen ears picked up a familiar sound – the distinct calls of his family. 25. With renewed determination, he followed the calls, his heart pounding with anticipation.

26. Finally, after what seemed like an eternity, Zico emerged from the dense foliage and was greeted by the joyous cries of his kin. 27. Tears of relief streamed down his face as he embraced his family, vowing never again to stray too far from their loving embrace.

28. From that day forward, Zico's adventurous spirit was tempered by wisdom and caution. 29. He understood the importance of staying close to his family, for in the vast and unpredictable rainforest, their unity was their greatest strength.

30. And whenever he heard the distant squawks of macaws, Zico would smile, remembering the fateful encounter that had taught him a valuable lesson about the wonders and perils of the Amazon jungle.
</story_5>
```

Please be advised that this approach unfortunately entails being "double-charged" for reading the input tokens in your prompt and single-charged for reading the output tokens of Claude's 4096-token response as input tokens. However, they will not be double-charged as output tokens.
