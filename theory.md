# Theory: awesome-llm-apps

This is a collection of small, separate AI apps that you copy and adapt, not a library you install. They cover agents, agent teams, RAG (retrieval-augmented generation: fetch relevant text first, then let the model answer from it), voice, MCP (Model Context Protocol, a standard way to offer tools to models) and generative UI. `agent_skills/` holds installable skills for coding agents.

Describes commit `b6d5306` (19 December 2026). Based on a sample of apps, not all of them.

## The core idea

Apps are self-contained, so there is no shared core. What repeats is a division of labour. The model does the fuzzy work: reading messy input, choosing a tool, writing text. Ordinary code holds the state, checks the rules and decides what counts as true.

The weaker demos trust the model's text and print it. The stronger ones treat model output as a proposal that code must accept. The frameworks (Google ADK, LangGraph, AG2, Agno, OpenAI Agents SDK, CopilotKit) change from app to app, but this boundary is the part worth copying.

## How it works

The clearest full example is `voice_ai_agents/insurance_claim_live_agent_team`, a voice agent that takes an insurance claim. One spoken sentence travels like this:

1. The browser sends audio and camera frames to `live_voice` in `live_demo/server.py`. Inside it, `client_to_gemini` checks and rate-limits each message, then forwards it to the live model.
2. `gemini_to_client` streams speech and transcripts back. When the claimant finishes a turn, `finalize` saves it, and `append_turn` raises `session.revision`.
3. That starts `_run_workflow_cached`, which runs the claim pipeline in the background. If the revision changed during the run, the stale result is discarded and the run repeats.
4. The pipeline, `create_workflow` in `agent.py`, mixes two kinds of step. Two `LlmAgent` steps extract facts and classify the claim into Pydantic schemas. Five `FunctionNode` steps, which are plain Python, validate fields, apply rules, build a checklist, choose the route and write the packet.
5. The voice model can also call tools itself. They are declared `NON_BLOCKING`, so it keeps talking while `execute_tool` works. `scheduling_for` marks an urgent result `INTERRUPT` and any other result `WHEN_IDLE`.

So a live model talks, a background pipeline does the careful work, and code makes the routing decision from the facts the model extracted.

The other folders reuse a few shapes:

- **Routing:** `run_pipeline` in `ag2_adaptive_research_team/router.py` goes triage, research, verify, synthesize.
- **Parallel work, then merge:** `mixture_of_agents` and `TourManager.run` in `ai_audio_tour_agent/manager.py`.
- **Grade, then fall back:** `corrective_rag.py` has a model grade each retrieved chunk. If any is irrelevant, or none were found, it rewrites the question and searches the web, provided a Tavily key is set.
- **Bounded loops:** the ADK course's `9_2_loop_agent` combines a completion check with `max_iterations`.
- **Scheduled jobs:** `always_on_agents/release_radar_agent` ranks releases with plain code and defaults to a dry run.

## What to learn from it

**1. Let the game engine be the referee.** In `ai_chess_agent.py`, the players can only call `available_moves` and `execute_move`. The `Game_Master` has `llm_config=False`, so no model judges legality. An illegal move returns an explanation, which lets the player try again. `seller_respond` in `ai_negotiation_battle_simulator/backend/agent.py` applies the same idea to turn order, though accepting an offer never checks the seller's minimum or the buyer's budget:

```python
pending = negotiation_state.rounds[-1] if negotiation_state.rounds else None
if (pending is None or pending["type"] != "buyer_offer"
        or pending["round"] != negotiation_state.current_round):
    return {"error": "The seller must respond to a buyer offer in the current round"}
```

**2. Check evidence in code, on both sides of the model.** `answer_question` in `rag_tutorials/agentic_typed_rag_pydanticai/agent.py` refuses before calling the model if retrieval is weak. Afterwards, `validate_grounded_answer` checks that every quote really appears in the cited chunk. One bad citation rejects the whole answer. This proves the quote exists, not that it supports the claim:

```python
citations = _valid_citations(answer, deps)
# Dropping a bad citation does not remove its unsupported claim from text.
if not citations or len(citations) != len(answer.citations):
    return Answer.insufficient_evidence(preflight.top_score)
```

For numbers, `check` in `financial_claim_verifier/verifier.py` goes further. For three fixed questions, it finds the table cells itself and recalculates the result with exact fractions.

**3. Only code may create certain facts.** `prepare_claim` in the insurance app's `policies.py` downgrades any evidence the model calls "received". Only the server's photo capture can grant that status, although a vision model still decides which document the photo shows. The same rule suits "test passed" or "payment made".

**4. Agree in summary before writing in detail.** In `game_design_agent_team.py`, story, gameplay, visuals and tech agents first each store a two or three sentence summary in shared `context_variables`. On the second pass, `update_system_message_func` removes the summary tool, trims the history and gives each agent all four summaries.

**5. Make reviewers independent, then make them argue.** `llm_panel_agent_team.py` asks several models the same question in parallel. In an optional second round (`--rebut`), each sees the others' findings under anonymous letters in a fresh random order, and is asked to answer UPHOLD, REJECT, CONCEDE or MISSED. The output marks contested findings for a person to check; it is not a vote.

**6. Keep an improvement only when it is measured.** `SkillOptimizer.optimize` in `self-improving-agent-skills/backend/adk_optimizer.py` scores a baseline, then each round makes one change, rescores and keeps only gains. It can hold back test cases to report overfitting, but does not undo the change if they regress. A candidate with more unreadable scoring replies than the current best is "inconclusive" and is not kept. By contrast, `critique_improvement_loop` always accepts the newest revision.

**7. Choose how much UI freedom the model gets.** The generative UI starter project shows three levels: React components the model only fills with props (`use-generative-ui-examples.tsx`), a fixed layout with changing data (`a2ui_fixed_schema.py`), and a layout composed by a second model (`a2ui_dynamic_schema.py`) from the approved components in `definitions.ts`. Start at the most restricted level that works.

**8. Pair a creative tool with a manual.** The MCP server in `ai-mcp-app-builder/apps/threejs-server/server.ts` offers `show_threejs_scene`, which takes scene code, and `learn_threejs`, which returns documentation. `threejs-app.tsx` runs the code only once it has fully streamed in.

**9. Describe video edits as data.** The `plugins/open-capture` tool renders from a validated JSON "screenplay", keeping recording time separate from edited story time. `evaluateCamera` in `src/compositor/motion.mjs` calculates a smooth camera position for any timestamp, so any frame can be rendered alone. For finding footage, `VideoStore` in `multimodal_video_moment_finder` embeds sampled frames and searches them by image or text, without a transcript.

**10. Bound every tool loop.** `openai_remote_mcp_bridge.py` limits tool calls, result size and discovery pages, and checks basic argument types before sending them. When the budget runs out, it asks for an answer from existing results. `build_paying_client` in `x402_paying_agent.py` enforces a price cap in code, not in the prompt.

**11. Ship skills with scripts, not only advice.** A skill is a `SKILL.md` folder the agent loads on demand. In `agent_skills/`, `notary/scripts/notary.py` checks each number in a report against evidence such as a file quote, logged command output or arithmetic. Command evidence expires when a file it names changes.

## Traps and limits

- **A named step may do nothing.** `TourManager.run` waits for a planner and never uses its result. In the AG2 team, the verifier's "insufficient" verdict is passed to the writer but never triggers more research.
- **A graph may not reach the answer.** In `knowledge_graph_rag.py`, relationship descriptions are collected into `path`, but the prompt contains only entity names and descriptions.
- **Keyword routing misfires.** `classify_query` in `multi_mcp_agent_router/agent_forge.py` matches substrings, so "author" contains "auth" and goes to the security agent.
- **A permission field may not be enforced.** `multi_agent_trust_layer.py` stores and narrows `allowed_domains`, but nothing checks it when an action runs. Its signature is a plain hash that its own comment calls simplified.
- **A price cap is not a budget.** The x402 cap applies per call, and its agent loop has no call limit.
- **Memory is often one process.** The PR review team keeps `REVIEWS` in a module variable on a single server instance, so a restart loses the data.
- **Generated code needs isolation.** `executeThreeCode` uses `new Function`, which is not a sandbox by itself; the surrounding host must provide one. The builder's own `McpAppPreview.tsx` loads server HTML through `srcDoc` with both `allow-scripts` and `allow-same-origin`, so that preview can reach the parent page. The scene effect also has no cleanup, so old animation loops can probably keep running after the code changes.
- **Streamlit reruns the whole script on each interaction.** Without a guard such as `ingested_source` in `corrective_rag.py`, every question would embed the document again. That guard compares only names or URLs, so changed content is missed.
- **Scheduled endpoints need protection.** The Release Radar trigger has no authentication in its code, although a request can turn off dry run.

## How to use it in your own work

- **Games:** expose legal actions as tools, keep rules in the engine, and return readable errors. Use a turn limit. For design documents, use the two-pass summary method.
- **3D:** pair a "run this scene" tool with a "learn the API" tool. Run code in an isolated frame, dispose of the old renderer before each rerun, and show errors to the agent.
- **Video:** have the agent write an edit plan as JSON, validate it, then render deterministically. Use frame embeddings to locate shots.
- **Agents:** begin with one model call plus code checks. Add an agent only when it needs different tools, runs in parallel or gives an independent opinion. Log which steps change the final result, and remove those that do not.
- **Voice:** separate the talking model from the working pipeline, and number each version of the input so late results can be rejected.

Choose this repository when you want a working starting point or want to compare frameworks. Do not treat an app as production-ready: login, lasting storage, spending limits and evaluation vary widely. Copy one folder, check its model names and dependencies, and test its failure paths first.

## Where to start reading

1. `advanced_ai_agents/autonomous_game_playing_agent_apps/ai_chess_agent/ai_chess_agent.py`: the smallest clear example of code as referee.
2. `rag_tutorials/agentic_typed_rag_pydanticai/agent.py`: evidence checks before and after the model.
3. `advanced_ai_agents/multi_agent_apps/agent_teams/ai_game_design_agent_team/game_design_agent_team.py`: shared summaries across specialists.
4. `advanced_ai_agents/multi_agent_apps/agent_teams/llm_panel_agent_team/llm_panel_agent_team.py`: independent review in one file.
5. `mcp_ai_agents/openai_remote_mcp_bridge/openai_remote_mcp_bridge.py`: a complete, bounded tool loop without an agent framework.
6. `voice_ai_agents/insurance_claim_live_agent_team/agent.py`, then `live_demo/server.py`: the pipeline, then the live session around it.
7. `generative_ui_agents/ai-mcp-app-builder/apps/threejs-server/server.ts`: an interactive 3D tool for agents.
8. `plugins/open-capture/src/compositor/motion.mjs`: camera motion that can be evaluated at any time.
9. `agent_skills/self-improving-agent-skills/backend/adk_optimizer.py`: measured improvement; read `optimize` first.
