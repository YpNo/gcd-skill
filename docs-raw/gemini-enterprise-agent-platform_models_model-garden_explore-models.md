# Model garden overview

Source: https://berlin.devsitetest.how/gemini-enterprise-agent-platform/models/model-garden/explore-models
Last updated: 2026-12-09

Some or all of the information on this page might not apply to Google Cloud Dedicated. See [Differences from Google Cloud](/gemini/platform/tpc-differences) for more details.














- 





[

Home

](https://berlin.devsitetest.how/)






- 








[

Documentation

](https://berlin.devsitetest.how/docs)






- 








[

AI and ML

](https://berlin.devsitetest.how/docs/ai-ml)






- 








[

Gemini platform

](https://berlin.devsitetest.how/gemini/platform)






- 








[

Models

](https://berlin.devsitetest.how/gemini/platform/models)












# Model garden overview 

















The Gemini platform's model garden is an AI/ML model library
that helps you discover, test, customize, and deploy models and assets from
Google and Google partners.

## Advantages of the model garden

When you're working with AI models, the model garden provides
the following advantages:

- Available models are all grouped in a single location

- The model garden provides a consistent deployment pattern for different
types of models

- The model garden provides built-in integration with other parts of
the Gemini platform such as model tuning, evaluation, and serving

- Serving generative AI models can be difficult. The Gemini platform handles
model deployment and serving for you

## Explore models

To view the list of available models in the Gemini platform and open source
foundation, tunable, and task-specific models, go to the
model garden page in the Google Cloud Dedicated console.

[Go to the model garden](https://console.cloud.berlin-build0.goog/agent-platform/model-garden) 

The model categories available in the model garden are:




| 
Category | 
Description | 
|




| 
Task-specific solutions | Most of these prebuilt models are
ready to use. Many can be customized using your own data. | 
|



To filter models in the filter pane, specify the following:

- **Tasks**: Click the task that you want the model to perform.

- **Model collections**: Click to choose models that are managed by Google,
partners, or you.

- **Providers**: Click the provider of the model.

- **Features**: Click the features that you want in the model.

To learn more about each model, click its model card.

## Model security scanning

Google does thorough testing and benchmarking on the serving and tuning
containers that we provide. Active vulnerability scanning is also applied to
container artifacts.

Third-party models from featured partners undergo model checkpoint scans to
ensure authenticity. Third-party models from HuggingFace Hub are scanned
directly by HuggingFace and their
[third-party scanner](https://huggingface.co/docs/hub/en/security-protectai)
for malware, pickle files, Keras Lambda layers, and secrets. Models deemed
unsafe from these scans are flagged by HuggingFace and blocked from deployment
in the model garden. Models deemed suspicious or those that have the
ability to potentially execute remote code are indicated in the
model garden but can still be deployed. We recommend you perform a
thorough review of any suspicious model before deploying it
within the model garden.

## Control access to specific models

You can set a [model garden organization
policy](/gemini/platform/models/control-model-access) at the organization, folder,
or project level to control access to specific models in the
model garden. For example, you can allow access to specific
models that you've vetted and deny access to all others.

## Learn more about the model garden

For more information about the deployment options and customizations that you
can do with models in the model garden, view the resources in
the following sections.

### Deploy and serve

Learn more about customizing deployments and advance serving features.

- [Deploy and serve open source model using Python SDK, CLI, REST API, or console](/gemini/platform/models/model-garden/use-models#deploy_a_model)

- [Deploying Gemma and making predictions](/gemini/platform/models/model-garden/deploy-and-inference-tutorial)

- [Serve open models with a Hex-LLM container on Cloud
TPUs](/gemini/platform/models/open-models/use-hex-llm)

- [Serving Gemma 2 with multiple LoRA adapters with HuggingFace DLC for PyTorch inference tutorial on Medium](https://medium.com/google-cloud/open-models-on-vertex-ai-with-hugging-face-serving-multiple-lora-adapters-on-vertex-ai-e3ceae7b717c) 

- [Use custom handles to serve PaliGemma for image captioning with HuggingFace DLC for PyTorch inference tutorial on LinkedIn](https://www.linkedin.com/posts/ivan-nardini_vertexai-huggingface-deeplearning-activity-7269824291238526976-oxuM?utm_source=li_share&utm_content=feedcontent&utm_medium=g_dt_web&utm_campaign=copy)

- [Deploy and serve a HuggingFace model](/gemini/platform/models/open-models/use-hugging-face-models)

- [Use xDiT GPU serving container for image and video generation](/gemini/platform/models/open-models/xdit)

- [Use vLLM to serve text-only and multimodel language models on Cloud GPUs](/gemini/platform/models/open-models/use-vllm)