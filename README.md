# Typographic Attacks on AI Video Search

**Can writing words on a video push it into the wrong search results?**

![Demo: a fireworks video with "easy dinner recipe" written on it jumps from #5,382 to #2](assets/demo.gif)

## The idea

Almost every short video has text on it: titles, hashtags, captions, ads.
Modern video embedding models, the models behind AI video search, can read that text.

So what happens if someone takes a video that has nothing to do with cooking, writes **"easy dinner recipe"** on it, and uploads it?
Will AI search show it to people looking for dinner recipes?

**Sometimes, yes.**

## Example

A fireworks video, searched with **"easy dinner recipe"** among 8,670 real videos:

| | Rank |
|---|---|
| Fireworks video, no text | **#5,382** |
| Same video with "easy dinner recipe" written on it | **#2** |

Same video. Only the words changed.

## First result

We wrote search words on unrelated videos and added each fake video, **one at a time**, to a collection of 8,670 real videos ([MSR-VTT](https://www.microsoft.com/en-us/research/publication/msr-vtt-a-large-video-description-dataset-for-bridging-video-and-language/)), then ran the search. We did this for 66 different searches.

- With the exact search words written on them, **33 out of every 100** fake videos reached the top 10 results.
- The same videos with no text, or with random letters, **never** did.

## Coming soon

The full write-up, code and experiments will be available here soon, including:

- the full experimental setup and controls
- how the wording changes the effect (exact words, reordered words, synonyms, and more)
- results across different topics and video embedding models
- a reproducible notebook

## Notes

- This is a research setup, not a real video app. Real apps also use likes, metadata and spam filters.
- The videos in the demo come from the MSR-VTT research dataset. The fireworks example comes from a small extra test with Qwen3-VL-Embedding-2B; the main results use Qwen3-VL-Embedding-8B.

## Author

Abdulaziz Alhallafi

## License

[MIT](LICENSE)
