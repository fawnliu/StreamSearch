# StreamSearch: What to Search and When to Answer in Streaming Video

[Dataset on Hugging Face](https://huggingface.co/datasets/alisn/StreamSearch)

StreamSearch evaluates whether a model can use visual and spoken cues in a live video stream to decide **what to search for on the web** and **when to answer**. Models can only inspect the stream up to the current moment. Even a correct answer earns no credit if it arrives outside the response window.

The benchmark contains **821 open-ended questions across 495 videos**. We group questions by the timing of the cue that identifies the search target.

| Regime | When the cue appears | Questions |
| --- | --- | ---: |
| Backward | Before the question | 127 |
| Instant | Around the time of the question | 238 |
| Future | After the question | 456 |

## Evaluation code

Coming soon.

## Citation

Coming soon.
