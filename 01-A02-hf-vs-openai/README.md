# A02: Hugging Face Transformers vs the OpenAI API

**Task:** compare two ways to put a language model to work, using the same tasks on both sides.
**Files:** `A02_Demo_HF_vs_OpenAI_KrhysKillingsworth_ITAI2376.ipynb` (open in Google Colab; API keys go in Colab Secrets, never in the notebook).

## What I tested
1. **Sentiment classification** on 12 labelled reviews, including sarcasm, mixed feelings and negation.
2. **Summarisation** of a short article, side by side.
3. **Convergence:** calling an open model through the OpenAI-style client using Hugging Face Inference Providers.

## Measured results (from the notebook)
| | Hugging Face DistilBERT (local) | OpenAI gpt-6-luna (hosted) |
|---|---|---|
| Accuracy on 12 reviews | 92% | 100% |
| Inference time | 111 ms total (9.2 ms/review) | 21.2 s total (1,764 ms/review, network included) |
| Cost | $0 on Colab | $0.000226 for 12 reviews |

## Takeaways
* Small fine-tuned specialists tend to be cheaper and faster on narrow, high-volume or sensitive tasks.
* Large hosted models handle tricky cases without training data and need no infrastructure, but you pay per token and send data off-site.
* Pick by workload, not by hype.
* **Caveat:** 12 reviews is too few to name an accuracy winner, and the latency gap is partly network overhead (12 separate requests vs one local batch).
