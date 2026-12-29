# Day 3: Why your AI forgets you

▶️ Video: coming Sun 10 Jan 2027

Time: about 10 minutes. No code needed. You need Ollama and the model from [Day 1](../Day-01-Your-Own-AI/).

## The one idea

The AI does not learn from your chat. Each time you press Enter, the app sends the **whole conversation** again, and the AI reads it from the start.

There is a limit to how much it can read. Think of a desk: when it is full and a new page comes in, the oldest page falls off. The size of the desk is called the **context window**, and it is counted in tokens ([Day 2](../Day-02-How-AI-Reads/)).

## New words today

| Word | Meaning |
|---|---|
| Context | The text the AI can look at, at one time |
| Context window | How much text fits, counted in tokens |
| Parameter | A setting |
| `num_ctx` | The setting for the size of the context window |

## Test 1: a new chat knows nothing

```
ollama run gemma3:1b
```

1. Type: `My name is Lokesh and I live in Berlin.` (use your own name)
2. Ask: `What is my name, and where do I live? One sentence.` It should know.
3. Type `/bye`, start the AI again and ask the same question. Your name is gone.

## Test 2: make it forget in the middle of a chat

Start the AI, then type these two lines, one after the other:

```
/set verbose
/set parameter num_ctx 512
```

The second line makes the desk very small: 512 tokens, about one page of text.

1. Tell it your name and ask it to remember it.
2. Ask: `Write four sentences about bread.`
3. Do the same with trains, rain, coffee and bicycles. In between, ask: `What is my name? One sentence.`
4. Watch the line `prompt eval count`. It grows with every message. When it suddenly gets smaller, the oldest page has fallen off the desk.

Type `/bye` and start again: the window is back to its normal size. You can't break anything.

<details>
<summary>What I got</summary>

| My message | Tokens it read | Answer about my name |
|---|---|---|
| Name, please remember it | 25 | |
| Bread | 56 | |
| Trains | 199 | |
| What is my name? | 340 | correct |
| Rain | 364 | |
| Coffee | 487 | |
| What is my name? | 434 | "I'm programmed to protect people's privacy" |
| Bicycles | 507 | |
| What is my name? | 501 | "I now know your name is Alex." |

It never said that it had forgotten something.

</details>

## Three habits for every AI

1. **New topic:** start a fresh chat with `/clear`.
2. **Long chat:** repeat the important facts in your question.
3. **Very long chat:** ask for a short summary and start a new chat with it.

## Why not a giant window?

Reading takes time. On my test computer without a graphics card, the AI needed 0.9 seconds to read 127 tokens, 6.9 seconds for 990 and 30.6 seconds for 3,390. A bigger window also needs more working memory.
