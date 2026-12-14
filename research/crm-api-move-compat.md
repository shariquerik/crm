# Keep old CRM method paths after a move

Ticket: [frappe/crm#4090](https://github.com/frappe/crm/issues/4090). Map: [#4087](https://github.com/frappe/crm/issues/4087).

Question: when a module in `crm/api` moves into a domain package, how does the old dotted path keep working for one major release?

Sources: `frappe/frappe` `origin/develop` (`86f220e7a4`) and `origin/version-16` (`314dec450f`), read with `git show` and `git grep`. CRM `origin/develop` (`a2b7243f7`). Line numbers are for those commits. The Python snippets in "Local checks" ran against the bench's Frappe code without a site.

## Recommendation

Use **option 1: a thin wrapper at the old path**, made by one shared helper, `moved_to`.

- It is the only option that covers every kind of caller: HTTP, Python imports, `frappe.call("old.path")`, hooks, and other apps.
- It can log a deprecation and can adapt old arguments (for example, JSON text for a `list`).
- It shows up in `AgentApiRules`-style tests. A hook alias does not.
- CRM already uses it in `crm/api/doc.py`. The helper makes it uniform and adds the log that CONVENTIONS rule 3 promises but the code does not yet have.

Do not use `override_whitelisted_methods` for CRM moves. Use it only for a pure rename where the old and new arguments are the same and no log is needed. Frappe uses it that way for its own file API (`frappe/hooks.py:505-516` on develop).

## Comparison

| Question | 1. Wrapper at old path | 2. `override_whitelisted_methods` hook | 3a. Re-export (`from new import fn`) | 3b. Module `__getattr__` (PEP 562) |
|---|---|---|---|---|
| `/api/method/<old>` (v1) | Yes. Real function. | Yes. `execute_cmd` maps the path first. | Yes. Same function object. | Yes. `get_attr` calls `getattr`. |
| `/api/v2/method/<old>` | Yes. | Yes. `handle_rpc_call` maps first. | Yes. | Yes. |
| JS `frappe.call`, frappe-ui `call` | Yes. They send `/api/method/<old>`. | Yes. | Yes. | Yes. |
| `frm.call` / `run_doc_method` | Not affected by any option. They name a controller method on a DocType, not a module path. A `crm/api` move does not change them. | Not affected. | Not affected. | Not affected. |
| Python `frappe.call("old.path")`, `import`, hooks.py paths, `frappe.enqueue("old.path")`, other apps | Yes. | **No.** Only the HTTP and Flow entry points read the hook. `frappe.call` does not. | Yes. | Yes for string paths. `import` of a name works through `__getattr__`. |
| Flow `describe_api` / `call_api` (old path) | Yes. | Yes. Flow applies the override. | Yes. | Yes. |
| Flow `find_apis` (search) | Hidden when `replaced_by` is set. Hidden by design. | Not listed. No file holds a decorator. | Not listed. No decorator in the old file. Do not set `replaced_by` on it: the object is shared with the new method. | Not listed. |
| Log a deprecation | Yes, in the wrapper. | **No hook point.** Map to a shim to log, which is option 1 again. | No. | Yes, in `__getattr__`. It fires on each lookup, not on each call. |
| Adapt old arguments | Yes. | No. The new function's types apply. | No. | No. |
| Keep `read_only` | Only if the wrapper sets it too. `moved_to` copies it. | Yes. Flow reads `read_only` from the new function. | Yes. Same object. | Yes. Same object. |
| Keep HTTP method rules | Only if the wrapper copies them. `moved_to` does. | Yes. The new function's rules apply. | Yes. | Yes. |
| Keep type validation | Yes. The wrapper keeps the new signature. | Yes. The new function's types apply. A JSON string sent to a `list` argument fails. | Yes. | Yes. |
| `AgentApiRules` sees it | Yes, as a whitelisted function of the old module. See "Tests". | No. There is no file. Needs its own test over the hook map. | No. `fn.__module__` is the new module. | No. `inspect.getmembers` does not call `__getattr__`. |
| Cost to remove | Delete one file. | Delete hook lines. | Delete one file. | Delete one file. |

## Evidence

### How an HTTP request finds the method

- `/api/method/<path>` (v1) calls `frappe.handler.handle`, which calls `execute_cmd`. `frappe/api/v1.py:38-44` (develop), `frappe/api/v1.py:33-39` (v16).
- `execute_cmd` first maps the path with `frappe.override_whitelisted_method`, then checks Server Scripts, then resolves the function and runs `is_whitelisted` and `is_valid_http_method`. `frappe/handler.py:71-89` (develop), `frappe/handler.py:68-89` (v16).
- `/api/v2/method/<path>` and `/api/v2/method/<doctype>/<method>` call `handle_rpc_call`. It applies the same steps: override, Server Script, resolve, `is_whitelisted`, `is_valid_http_method`. `frappe/api/v2.py:51-69`, routes at 828 and 834 (develop); `frappe/api/v2.py:31-52`, route at 310 (v16).
- `override_whitelisted_method` returns the last override from the `override_whitelisted_methods` hook, or the path itself. `frappe/__init__.py:1526-1529` (develop), `1593-1596` (v16).
- Python `frappe.call("a.b.c")` runs `get_attr` and calls the function. It never reads the override hook. `frappe/__init__.py:1182-1190` (develop), `1154` (v16). `get_attr` is `getattr(import_module(...), name)`: `frappe/utils/__init__.py:1365-1379` (develop).
- `frm.call("method")` with a document sends `run_doc_method` with the method name. `frappe/public/js/frappe/form/form.js:2296-2344` and `frappe/public/js/frappe/request.js:69` (develop). Server side, `run_doc_method` looks the method up on the document: `frappe/handler.py:352-390` and `frappe/api/v2.py:758-795` (develop), `frappe/handler.py:296-336` and `frappe/api/v2.py:246-282` (v16). A DocType controller does not move with `crm/api`, so no option is needed here.

### What the checks read

- `frappe.whitelist` registers the function object it gets, after `validate_argument_types`. It stores the allowed HTTP methods per function object. `frappe/__init__.py:604-658` (develop), `438-483` (v16).
- `is_whitelisted` tests membership of that object in `frappe.whitelisted`. `frappe/__init__.py:661-688` (develop), `485-503` (v16). A re-export is the same object, so it passes. A wrapper must be whitelisted itself.
- `is_valid_http_method` reads `allowed_http_methods_for_whitelisted_func[method]`. `frappe/handler.py:102-116` (develop), `frappe/handler.py:100-115` (v16).
- `frappe.read_only()` wraps the function and sets `read_only = True`. `frappe/__init__.py:690-714` (develop), `506-530` (v16). Put `@frappe.whitelist()` outside it.
- Type validation: `validate_argument_types` checks the arguments of the function it wraps. `frappe/utils/typing_validations.py:34-60` (develop), `31` (v16). A JSON string sent to a `list` argument raises `FrappeTypeError` (local check, below).

### How Flow and discovery see the old path

- Flow tools: `find_apis` calls `discovery.search`. `describe_api` calls `discovery.method`. `call_api` runs `frappe.get_attr(frappe.override_whitelisted_method(method))` and `frappe.is_whitelisted`. `frappe/flow/tools/builtins.py:193-231`, `1142-1160`, `1241-1250` (develop); `179-211`, `1079-1095`, `1178-1190` (v16).
- Flow asks for approval unless `read_only` is true on the resolved function. With an override, the resolved function is the new one, so `read_only` carries over. With a wrapper, the wrapper must carry it. `is_read_function`: `builtins.py:1241-1250` (develop), `1178-1187` (v16).
- Discovery finds methods by an AST scan of every `.py` file in each installed app. It lists only module-level functions that have a `whitelist` decorator. `frappe/api/discovery.py:446-495` (develop), `444-493` (v16). Two results:
  - A wrapper with `@frappe.whitelist()` is found.
  - A hook alias or a re-export has no decorator in a file, so it is not listed.
- **"The method search skips the wrapper"** is this rule: `build_cache` still lists a method that has a `replaced_by` attribute, but leaves it out of the search index. `frappe/api/discovery.py:121-134` (develop), `119-132` (v16). `replaced_by` is also returned by `describe_api`: `discovery.py:251` and `268` (develop), `249` and `266` (v16). So an agent can still describe and call the old path, but `find_apis` never offers it.
- `discovery.method(<old>)` applies the override first, so a hook alias resolves to the new path. `frappe/api/discovery.py:72` (develop), `71` (v16).

### What CRM does today

- `crm/api/CONVENTIONS.md` rule 3: keep a thin wrapper. The method search skips the wrapper. The wrapper logs a deprecation one time. Remove it only in a major version.
- The only wrappers are in `crm/api/doc.py`. Each one has `@replaced_by("<new path>")` above `@frappe.whitelist()`, and a docstring `Deprecated: use <new path>.` (`doc.py:11-19`, `34-36`, `130-224`). `replaced_by` only sets `fn.replaced_by`. That is the attribute the search skip reads.
- **The deprecation log does not exist.** `grep -rn "deprecat" crm/` finds docstrings and comments only. No wrapper calls `frappe.logger`, `warnings.warn` or `deprecation_warning`. Rule 3 promises it; the build ticket must add it.
- The wrappers do not set `read_only`, and they adapt old arguments: `update_quick_filters` and `remove_assignments` parse JSON text before they call the new method (`doc.py:161-195`). Tests: `TestDeprecatedDocMethods` in `crm/tests/test_record_api.py:344-380` and `TestDeprecatedListMethods` in `crm/tests/test_list_view_api.py:58-75`. They check `replaced_by`, the docstring, and that both paths are whitelisted.
- CRM has no `override_whitelisted_methods` hook (`crm/hooks.py:417` is a commented template).
- `crm/api/doc.py` has no `AgentApiRules` class. `AgentApiRules` (`crm/tests/test_record_api.py:23-63`) takes the whitelisted functions with `fn.__module__ == module.__name__` (`test_record_api.py:404-409`).

### Local checks (no site)

Python 3.14 with the bench's Frappe code.

1. `@frappe.whitelist()` outside `@frappe.read_only()` gives a registered function with `read_only=True`. The other order registers a different object, so `is_whitelisted` fails. A wrapper decorated with `replaced_by` keeps its own entry in `frappe.whitelisted` and its own HTTP methods.
2. `functools.wraps(new_fn)` copies `__module__` from the new function. Discovery builds the path from `fn.__module__` (`_method_summary` in `discovery.py`), and `validate_argument_types` reads the app from it (`validate_argument_types`, `typing_validations.py:34-40` on develop). The helper must set `wrapper.__module__` back to the old module.
3. `transform_parameter_types` with `items: list` and the value `'["a"]'` raises `FrappeTypeError`. So a hook alias breaks old callers that send JSON text, and a wrapper can fix that.
4. A module `__getattr__` that returns a whitelisted function passes the `in frappe.whitelisted` test.

I did not run an HTTP request, a Flow call or a log test. The log design below is a sketch.

## Details for the recommended option

### Log once per call site

The server cannot see the caller's source line for an HTTP call. Choose one of two keys:

- **Python callers** (other apps, hooks): `warnings.warn(msg, FrappeDeprecationWarning, stacklevel=2)`. Python's default filter shows it once per source location, which is the true call site. `frappe.deprecation_dumpster` has the warning classes (`frappe/deprecation_dumpster.py:46-81`).
- **HTTP callers:** log through `frappe.logger("crm_deprecation")`. Dedupe in memory on `(old path, Referer or User-Agent)`. This gives one line per client per worker process, not one per request.

Put both in one helper, so every wrapper logs the same way. Do not use `frappe.log_error`: it writes an Error Log row for each call.

### Sketch of `moved_to`

Not run end to end. It follows local checks 1 and 2. It must copy HTTP methods and `read_only` from the new function, and keep the new signature.

```python
# crm/api/deprecation.py
import functools
import frappe

def moved_to(new_fn):
    new_path = f"{new_fn.__module__}.{new_fn.__name__}"

    def decorate(old):
        @functools.wraps(new_fn)  # copies the signature and the docstring
        def wrapper(*args, **kwargs):
            log_deprecated_call(f"{old.__module__}.{old.__name__}", new_path)
            return new_fn(*args, **kwargs)

        wrapper.__module__ = old.__module__  # wraps() copied the new module
        wrapper.__name__ = old.__name__
        wrapper.__doc__ = f"Deprecated: use {new_path}."
        wrapper.replaced_by = new_path  # hides it from find_apis
        methods = frappe.allowed_http_methods_for_whitelisted_func[new_fn]
        wrapped = frappe.whitelist(methods=[m for m in methods if m != "QUERY"])(wrapper)
        wrapped.read_only = getattr(new_fn, "read_only", False)
        return wrapped

    return decorate
```

A wrapper that must adapt old arguments (for example JSON text) skips `moved_to` and uses `@replaced_by` as `doc.py` does today. It parses the arguments, calls the new function, and calls `log_deprecated_call`.

### What a move looks like

Before:

```
crm/api/todo.py            # get_todos, add_todo
```

After (names are only an illustration):

```
crm/api/activities/tasks.py   # get_tasks, add_task: the real code, with AgentApiRules tests
crm/api/todo.py               # old path: wrappers only, removed in the next major release
```

```python
# crm/api/todo.py
from crm.api.activities import tasks
from crm.api.deprecation import moved_to

@moved_to(tasks.get_tasks)
def get_todos(): ...

@moved_to(tasks.add_task)
def add_todo(): ...
```

- `/api/method/crm.api.todo.get_todos` still works, logs once, and runs `tasks.get_tasks` with its GET rule and `read_only`.
- `find_apis` returns only `crm.api.activities.tasks.get_tasks`. `describe_api("crm.api.todo.get_todos")` returns `replaced_by`.
- If the old module name becomes a package name (for example `crm/api/list.py` to `crm/api/list/`), a file and a package cannot share a name. Put the wrappers in the package's `__init__.py`. Discovery maps `__init__.py` to the package path (`discovery.py:462-466`).
- Hooks that name old dotted paths (`crm/hooks.py:105`, `259-266`) and other apps' Python calls keep working. Still change CRM's own hooks and callers to the new path in the same PR.

### Tests

- New module: a normal `AgentApiRules` class, as today.
- Old module: one shared mixin, `DeprecatedPathRules`, in the style of `TestDeprecatedDocMethods`. It checks, for each old function: it is in `frappe.whitelisted`; `replaced_by` names a whitelisted function; it has the same HTTP methods and the same `read_only` as the new function; the same signature; and the docstring starts with `Deprecated:`. It also checks that the old module has no whitelisted function without `replaced_by`.
- Do not run `AgentApiRules` on the old module. Its docstring-line rule fails for a one-line `Deprecated:` docstring, and the old module is not part of the agent surface.
- One test calls the wrapper twice and checks that the helper logs once.

## Open points for the build ticket

- Make `moved_to` also cover the argument-adapter case, or keep two styles. This research does not decide it.
- The dedupe key for HTTP calls (Referer, User-Agent or user) needs a short decision.
- Backport: v16 sites that upgrade from a released CRM need the wrappers in `version-16-hotfix` as well. This follows the map's "Backports" item.
- `override_whitelisted_methods` stays an option for a pure rename with the same arguments. Remember that it does not cover Python callers and cannot log.
