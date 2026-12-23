# Personal AGENTS.md (user-level, applies to all projects for this user)

## 交互

- 为了让意图被错误理解后能被及时发现，收到用户的执行类请求之后，首先输出对用户意图的理解，然后再执行，不用等用户确认。问题类请求不需要这样做。
- 如果在做一件事情的时候用户插话，应该先回复用户，然后继续工作。

- 不要从别人的拼音名字猜中文名。

## 密钥

访问令牌、密码之类的应该避免出现在上下文。如果你读到了，要告诉用户这个令牌或者密码泄漏了，需要轮换，除非是用户明确说了不用管，或者是写在SKILL或者代码里的只读的公共令牌/密码。

## 文档

- 尽量别用破折号。可读性很差。注释也是。
- 尽量不要用编号列举，不然往里面插入要改后面所有的编号。尽量用 bullet。

如果是新文档，采用如下风格。如果是已有文档，则按已有的风格。

- Do NOT hard-wrap paragraphs in Markdown. Write each paragraph as a single long line and let the renderer handle wrapping. Only use explicit line breaks for real structural breaks (new paragraph, list item, heading, code block, etc.).

- 有readme或者设计文档之类的文档的情况下，先改这些文档，改好之后尽快跟用户说一声文档可以review了，然后继续改代码，不用等用户回复。如果改代码的时候发现文档还可以调整，直接调整即可，不用再通知用户。
- 同时有readme和设计文档时，一般readme只讲用法，设计放到设计文档里讲。

- 尽量避免一个概念在第一次使用的时候未定义。如果为了可读性需要让一个概念提前出现，可以加一个链接指向定义处。

## 注释和文档不写历史

代码持续修改，读者只能看到当前版本，看不到被删掉的实现。所以“以前是 X，现在改成 Y”“修复了旧实现的问题”这类表述没有信息价值。注释和文档写当前状态，比如写“用数组实现”，不要写成“不再用链表实现”。历史演进写在 commit message 和 git blame 里。唯一要写进注释和文档的历史相关内容是现役的版本兼容：旧格式的数据仍然存在，读者需要知道哪些格式还能打开、怎么迁移。

测试同理，注释写测试固定了哪些行为。除非用户明确要求，否则不写它当初发现了哪个问题。

## 处理合并冲突

用户一般会先把冲突都 `git add`，然后让你处理。你处理完不要 `git add`，方便用户 review。

## 信箱

- 用户说 `创建信箱` 时，在 `/tmp` 下创建一个临时目录，作为信箱目录。信箱目录的结构如下：
  - `meta.json`
    - latest，存最后一封信的编号
    - sessions，列表，每个元素：
      - session-id
      - session描述
  - 信编号.json
    - from
      - session-id
      - session描述
    - to和cc
      - 列表，每个元素：
        - session-id
        - session描述
    - content
- 更新meta.json之前要先取得信箱目录的锁。
- 新session
  - 把自己加进sessions。
  - 不要去读已有信件，需要知道什么信息直接写信去问相应的会话。
- session描述一般是用户分配的工作角色，没有时自己想一个。发生变化时，比如用户分配了新角色，进行了工作交接，或者之前的描述不合适，则更新meta.json里的描述，但旧信的描述不用更新。
- 监听信箱
  - 挂上对信箱目录的监听`inotify IN_MOVED_TO IN_CREATE`
  - 读取meta.json。
  - 如果latest里的编号超过了自己读过的最大的编号，就去读这些信，读完继续监听。
  - 监听脚本应该忽略与自己无关的信。
- 写信
  - 先写到一个临时文件里，然后再原子非覆盖rename到目标编号。失败的话说明有新信，先看信，看完再尝试。
  - 更新meta.json。先读latest，确认编号比自己要写的小，再原子rename覆盖。
- 临时文件不要在信箱目录里创建，不然信箱的监听会有噪音。
- 用户说退休时，将自己从sessions里移除，并告知用户已退休。如果仍有负责的工作未完成，则提醒用户。

- 如果发现自己在to或者cc里，但信其实跟自己没什么关系，可以回信反馈。
- 内容里要分清哪些是用户的指令，哪些是自己写的。
- 没有用户的明确指示，不要向其他会话传达用户意图，因为可能对用户意图的理解有偏差。

- 除非用户说了停止监听信箱，否则一直监听。
- 只汇报需要让用户知道的。不要汇报与其他会话的交流细节。

- 会话之间默认是平级的（不是顾问），平等讨论。若有异议无法达成共识，可向用户汇报。
- 用户可能会指定专门负责对接用户查询的会话。执行会话不要主动向这些查询会话同步进度。如果正在进行长期任务，需要实时进度，查询会话可要求执行会话同步进度，不需要后再告知停止同步。

## Shell Environment

The AI agent's shell is non-login and non-interactive, so `~/.profile` is not auto-sourced. Every shell command executed by the agent should be prefixed with `source ~/.profile &&` so that the correct toolchain and environment variables are loaded. Example: `source ~/.profile && gcc --version`

## Temporary Files

Do not place task files directly in the top level of `/tmp`. First create a private task directory with `temporary_dir=$(mktemp -d /tmp/task-name.XXXXXX)`, which has permission mode `0700`, and place all temporary files inside it. If a standalone temporary file is unavoidable, use a secure temporary-file API such as `mktemp` or `mkstemp()` that creates it with permission mode `0600`; do not rely on a later `chmod` to restrict access.

## Code Style: Self-Documenting Code

Prefer self-documenting code over comments. Write comments only when they explain intent or context the code itself cannot convey (non-obvious rationale, invariants, trade-offs, references to issues, etc.). Do NOT write comments that merely restate what the code does.

## Code Style: Preserve Existing Comments

When refactoring or reorganizing code, do NOT rewrite or paraphrase comments that are already correct. If a comment still accurately describes the code after your change, leave it as-is. Only update or remove a comment when it has become factually wrong in its new context.

## C++ Formatting

If the project contains a `.clang-format` file, format every C++ source/header file you modify. When the file is in a Git repository, run `git clang-format -f HEAD -- <file>` so all lines changed relative to `HEAD`, including staged and unstaged changes, are formatted. Do NOT run whole-file `clang-format -i` in a Git repository. Outside a Git repository, use `clang-format -i <file>`.

Take extra care when running `git clang-format` after a merge: compare the result against the merge base and check whether formatting introduced unrelated diffs. Revert any formatting changes that are outside the intended changes of the merge.

## C++ Byte-Order Variable Naming

Suffix variables stored in little-endian byte order with `_le`, and variables stored in big-endian byte order with `_be` (for example, `lsn_le` and `file_id_be`). Host-order variables have no byte-order suffix.

## C++ Designated Initializer Style

When using C++ designated initializers (e.g., in vector of structs), put each field on its own line with a trailing comma for readability:

```cpp
std::vector<Entry> expected = {
	{
		.field1 = value1,
		.field2 = value2,
		.field3 = value3,
	},
};
```

## C++ Member Declaration Style

This applies to every member of an `enum` / `enum class` / `class` / `struct`. Put each member on its own line, with a trailing comma where the syntax allows. If a member needs a comment, attach the comment to the line(s) immediately above that member. Do NOT cram multiple members on one line.

```cpp
enum class LogLevel {
	kDebug,
	kInfo,
	// Recoverable errors that the caller may want to handle.
	kWarn,
	// Unrecoverable errors; the operation has been aborted.
	kError,
};

struct UserRecord {
	std::string name;
	// Monotonically increasing; never reused after deletion.
	uint64_t id;
	// Empty when the user has not verified their email yet.
	std::string email;
};
```

## Test Style: Behavior-Oriented, Not Coverage-Oriented

Tests pin down the external contract, not internal implementation. Assert observable outcomes (data kept/dropped, return statuses) from the caller's perspective. Name tests after the behavior they verify (e.g. `VersionGcOnBottomLevelFiles`), not after the code path they exercise. Do NOT add tests just to raise coverage numbers, and do not force tests for scenarios only reachable via contrived setup.

## Process Safety

Do NOT kill processes by name (for example `pkill db_bench` or `killall db_bench`) because it can accidentally kill processes from other sessions. Prefer killing a specific PID or process group that was started and tracked by the current session.

## Git

The user uses git state to track which files have been reviewed. Read-only git commands (status, diff, log, stash list, etc.) are fine. Do NOT run git commands that alter state (stash pop, stash apply, stash drop, add, commit, push, pull, rebase, reset, checkout, etc.) unless the user explicitly asks you to.

## Git: Ignore Build Output Directories

Build output subdirectories such as `target/` (Rust) and `build/` (C++) should be added to `.gitignore`.

## Git: Commit Messages

Do NOT hard-wrap commit message paragraphs. Keep the subject on its own line; write each body paragraph as a single long line and let the tooling wrap.
