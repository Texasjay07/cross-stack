# Task Decompose

## When To Use

Step 3 of `./handle-task.md`, every time an entry of work is broken into Actionable Items. It is never matched like an Execution Playbook.

## Steps

1. **Read** the Sub-plan's `How`, `Current Delta` and `Final Verification`, and the code in its file scope (`principle-decompose-tasks`).
2. **Break the Task into Actionable Items.** Each has one outcome and is, ideally, a modular piece of code that could be tested on its own. Give each:
   * its outcome, in one sentence;
   * the files it touches, all inside the Task's file scope;
   * a mark if it changes the Verification Layer, such as a fixture the Sub-plan's `How` asks for. `./handle-task.md` step 4.1 hands such an item to a Verification Handler.
3. **Order them.** An item comes after every item it builds on. When several items build on nothing in common, their order does not matter.
4. **Place the verification points**, up front, with judgment (`principle-incremental-verification`). A point goes after an item that should make one or more `final verification` items pass, or wherever a mistake would be costly to find later. For each point, list the `final verification` items expected to be met by then. No point is needed after the last item: the Task's own verification of the whole layer runs there anyway (`./handle-task.md` step 5.2).
   # TODO (E-b, undecided): every verification runs the whole layer, unless the layer is too slow. The sub-agent never sees the layer, so who decides on a smaller set, and how? See the TODO in `./handle-verification.md`, "Run A Verification" step 3.
5. **Return** the ordered list of Actionable Items, each with its outcome, files, layer mark and verification point, if it has one.

# TODO: first version, written from the decisions so far (one outcome per item, ideally testable on its own; an item after what it builds on; verification points planned up front with judgment; the whole layer at the end of every Task; no check that the breakdown covers the Sub-plan). Revisit when you want to put more thought into it.
