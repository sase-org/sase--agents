#gh:gh_sase-org__sase Can you help me fix `sase listen`? See the command output below for context. #plan %m:@xlarge 
```
❯ sase listen render https://arxiv.org/abs/2611.06946 -e full
♪ Beyond the Agent Harness: Boundary Criteria for Software-Factory Orchestration - A Single-Operator Case Study
  arxiv.org

✓   Fetch article arxiv.org · 13,977 words                                                                                                                                                                                                                       2.6s
✗   Write script  Article script writing failed: Gemini writer request failed (HTTP 404). 404 NOT_FOUND. {'error': {'code': 404, 'message': 'models/gemini-3.1-pro-preview is not found for API version v1, or is not supported for generateContent. Call Mod…   2.2s
·   Plan episode
·   Synthesize
·   Quality gates
·   Master audio
·   Save episode
·   Publish
✗ sase listen render failed during Write script (exit 1)
  Article script writing failed: Gemini writer request failed (HTTP 404). 404 NOT_FOUND. {'error': {'code': 404, 'message': 'models/gemini-3.1-pro-preview is not found for API version v1, or is not supported for generateContent. Call ModelService.ListModels to see the list of available models and their supported methods.', 'status': 'NOT_FOUND'}}.
  hint: Re-run the command or choose another Gemini writer model.
```