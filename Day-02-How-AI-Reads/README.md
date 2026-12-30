# Day 2: How an AI reads and writes

▶️ Video: coming Thu 7 Jan 2027

Time: about 10 minutes. No code needed. You need Ollama and the model from [Day 1](../Day-01-Your-Own-AI/).

## The one idea

An AI doesn't read letters. Your text is cut into small pieces called **tokens**, and each piece has a number. The AI gets only the numbers. It also writes one token at a time.

That is one reason why it struggles to count the letters in a word. A small model is also simply bad at counting.

## New words today

| Word | Meaning |
|---|---|
| Token | A small piece of text: a whole word, a part of a word, or one sign |
| Prompt | The text you type |
| Verbose | "Talk more": Ollama shows numbers after each answer |
| Prompt eval count | How many tokens the AI read |
| Eval count | How many tokens the AI wrote |
| Eval rate | How fast it wrote, in tokens per second |

## Step 1: start the AI and switch on the numbers

```
ollama run gemma3:1b
```

When you see `>>>`, type this and press Enter:

```
/set verbose
```

You should see `Set 'verbose' mode.`

## Step 2: count the tokens of a word

Type `hello` and press Enter. Under the answer, find this line:

```
prompt eval count:    10 token(s)
```

Nine of the ten are an envelope, which the app puts around every message so the AI knows who is speaking. So:

**tokens in your word = prompt eval count minus 9**

Before each new word, start a fresh chat. Otherwise the older messages are counted too.

```
/clear
```

To stop, type `/bye` and press Enter.

## What I got

| Text | Tokens |
|---|---|
| hello | 1 |
| strawberry | 1 |
| s t r a w b e r r y | 10 |
| refrigerator | 2 |
| unbelievable | 3 |
| I love strawberries | 3 |
| health insurance | 2 |
| Krankenversicherung (the same in German) | 4 |
| residence permit | 3 |
| Aufenthaltserlaubnis (the same in German) | 5 |
| 1234567 | 7 |
| नमस्ते (namaste) | 1 |

These numbers are for `gemma3:1b`. Other AI models cut text differently.

A simple rule for English: 100 tokens are about 75 words.

## Your task

1. Count the tokens of a long word in your own language.
2. Ask: `Write the word lamp backwards. Answer with one word.`
3. Write your word and its number in the comments of the video.

<details>
<summary>What I got for lamp</summary>

"Man", eight times out of eight. The right answer is pmal.

</details>
