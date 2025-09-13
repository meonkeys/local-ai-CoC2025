# research and ideas

## to do

- [x] research
    - [x] hardware
    - [x] software
- [x] finish outline
- [x] start slides
- [x] screenshots
- [ ] diagrams
- [ ] share source code

## outline / ideas

* intro
    * thanks to Apache, C|C organizers, especially volunteers
    * frame discussion
        * lots of material to cover
        * focus is on basics (quick start) and differentiation (cloud vs. local)
        * detailed code of conduct for this talk
            * follow <https://communityovercode.org/conduct/>
            * save ideological & existensial discussions for the hallway track
            * be kind, be curious, raise your hand when you think "yes, and"
            * slow me down if I'm going too fast
            * conflict? strive to understand (don't strive to "win")
            * taking notes on a device? try staying offline
            * online? be picky about search results/sources/prompts/etc. and be prepared to share them
    * cloud vs. local
        * cloud
            * quick scaling, great for a one-off training (but who does that?), terrible for sparse-use online AI services
            * not simple! effective costing is complex, autoscaling is complex, gotta learn/use one or more clouds
                * find virtual machine type, compare features & costs of different virtual machine options, configure firewall, configure billing, confirm identity with government-issue ID, request service quota increase, pay one-time setup fee, deal with a dozen emails about cost anomaly detection, deal with capacity issues when the instance type you want is exhausted
            * never offline, obviously
            * OpEx
        * local
            * private, offline
            * _way_ cheaper (~weeks to recover investment cost)
            * best for tinkering: e.g. measure/watch power usage
            * scale is scoped "...to what’s reasonable for a small group. A bare metal server can scale (to a degree) within its box. It can scale automatically by using more or less power according to compute demand, and manually when you upgrade hardware components (say, adding another hard drive)."
            * CapEx
        * hybrid: not covered, but also possible and interesting
* concepts/terminology
    * chat / text generation
    * embedding, vision, tools, thinking/reasoning, multi-modal, structured output
    * tools
        * function calls (the LLM generates code to call a function)
        * MCP servers
    * RAG w/Mifos and Fineract docs? (or is this just "upload" & chat?)
    * streaming
    * model parameters
    * agents
    * CPU, GPU, APU, NPU, TPU
* TODO: ideas... vllm, Open WebUI, ollama, LM Studio, Nextcloud AI, LocalAI, LocalAGI, LocalRecall, chroma, comfyui, InvokeAI
* [khoj](https://khoj.dev)
    * AGPL license
* [LocalAI](https://localai.io)
    * MIT license
    * self-host on server or desktop, web UI, OpenAI-compatible API
    * local models
* [gpt4all](https://gpt4all.io)
    * MIT license
    * desktop UI, OpenAI-compatible API
    * local and remote models (including self-hosted LocalAI!)
* see Aru Sharma's work
* monitoring
    * btop w/GPU support
* thanks

## research

* https://github.com/nomic-ai/gpt4all/wiki/Frequently-Asked-Questions
* https://llm-explorer.com
* https://duckduckgo.com/?q=gpu+mini+pc+linux+llm&t=ffab&ia=web
* https://www.reddit.com/r/MiniPCs/comments/1cyvaj2/best_mini_pcs_for_working_with_small_llms_locally/
* https://www.reddit.com/r/MiniPCs/search/?q=gpu&type=posts&t=year&cId=dd2a31c7-c645-4997-8139-544e0359b291&iId=2c6fe95e-c68c-41ac-9904-53ddeb5221ef
* https://www.reddit.com/r/MiniPCs/comments/1hxtacs/2025_general_mini_pc_guide_usa/
* [2025 General Mini PC Guide USA](https://docs.google.com/spreadsheets/d/14hlhWYL4agfXEk5C7Be0aTwUWVbu11i4f1fdIrXOyUw/edit?gid=184171369#gid=184171369)
* https://www.reddit.com/r/LocalLLM/
* https://www.reddit.com/r/LocalLLM/comments/1mtrhi6/test_fully_local_ai_fitness_trainer_qwen_25_vl_7b/
* [GitHub - gabber-dev/gabber: Build AI applications that can see, hear, and speak using your screens, microphones, and cameras as inputs.](https://github.com/gabber-dev/gabber)
* [n8n - Secure Workflow Automation for Technical Teams](https://github.com/n8n-io/n8n) (not FOSS)
* https://www.reddit.com/r/LocalLLM/comments/1mvdodd/gpu_choice/
* [NVIDIA Jetson Ecosystem](https://developer.nvidia.com/embedded/ecosystem)
* [2nd/etc. connections at NVIDIA](https://www.linkedin.com/search/results/people/?heroEntityKey=urn%3Ali%3Aorganization%3A3608&keywords=nvidia&origin=CLUSTER_EXPANSION&position=0&searchId=f9db7ecf-6118-46c0-a340-4024b124cadd&sid=wU5)
* https://superuser.com/questions/96739/is-there-a-method-to-export-the-urls-of-the-open-tabs-of-a-firefox-window
* https://ai.google.dev/gemma/docs/capabilities/function-calling
* https://platform.openai.com/docs/guides/function-calling
* https://docs.vllm.ai/en/latest/features/tool_calling.html
* https://en.wikipedia.org/wiki/Tensor_Processing_Unit
* https://en.wikipedia.org/wiki/Neural_processing_unit
* https://en.wikipedia.org/wiki/Vision_processing_unit
* https://en.wikipedia.org/wiki/Physics_processing_unit
* [LocalAGI](https://github.com/mudler/LocalAGI)
* [Experimenting with Local LLMs on macOS | Fatih's Personal Blog](https://blog.6nok.org/experimenting-with-local-llms-on-macos/)
* [What I've learned about writing AI apps so far | Seldo.com](https://seldo.com/posts/what-ive-learned-about-writing-ai-apps-so-far)
* https://selfh.st
