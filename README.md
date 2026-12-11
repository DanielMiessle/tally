# Tally

**A local rule engine for transaction classification.** Pair it with an AI assistant to eliminate the manual work.

Works with Claude Code, Codex, Copilot, Cursor, or any command-line AI agent.

## Install

**Linux / macOS**
```bash
curl -fsSL https://tallyai.money/install.sh | bash
```

**PowerShell**
```powershell
irm https://tallyai.money/install.ps1 | iex
```

## Quick Start

```bash
tally init ./my-budget      # Create budget folder
cd my-budget
tally workflow              # See next steps
```

Tell your AI assistant: *"Use tally to categorize my transactions"*

## Documentation

Full documentation is available at **[tallyai.money](https://tallyai.money)**:

- [Quick Start](https://tallyai.money/quickstart.html) - Get running in 5 minutes
- [Guide](https://tallyai.money/guide.html) - Using Tally with AI assistants
- [Reference](https://tallyai.money/reference.html) - merchants.rules and views.rules syntax
- [Formats](https://tallyai.money/formats.html) - settings.yaml and CSV format strings

## Commands

| Command | Description |
|---------|-------------|
| `tally init` | Create a new budget folder |
| `tally workflow` | Show context-aware next steps |
| `tally up` | Generate HTML spending report |
| `tally discover` | Find uncategorized transactions |
| `tally explain` | Explain merchant classifications |
| `tally inspect` | Analyze CSV structure |
| `tally reference` | Show full syntax reference |

## License

MIT


## Performance: Avoiding N+1

The #1 performance issue we see — here's how to prevent it.

### ❌ Bad (N+1)
```java
List<User> users = userRepo.findAll();
for (User u : users) {
    List<Post> posts = postRepo.findByUserId(u.getId());  // N queries!
}
```

### ✅ Good (JOIN FETCH)
```java
@EntityGraph(attributePaths = {"posts"})
List<User> users = userRepo.findAllWithPosts();
```

### ✅ Good (Batch query)
```java
List<String> ids = users.stream().map(User::getId).toList();
Map<String, List<Post>> postsByUser = postRepo.findByUserIdIn(ids)
    .stream().collect(groupingBy(Post::getUserId));
```

### Detect N+1 in dev
Enable Hibernate statistics and watch for `PrepareStatement` count exceeding expected.
We also have an `@NPlusOneDetector` aspect — look for it in `dev` profile logs.


## Examples

Check out the `examples/` directory for real-world usage:

| Example | Description |
|---------|-------------|
| [basic-client](examples/basic-client) | Minimal REST client usage |
| [spring-boot](examples/spring-boot) | Full Spring Boot integration |
| [batch-processor](examples/batch-processor) | Async processing with queues |
| [kubernetes](examples/kubernetes) | Helm chart + manifests |

All examples are runnable: `cd examples/<dir> && ./mvnw spring-boot:run`
