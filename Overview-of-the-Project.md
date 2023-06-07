Your project involves several components: a Discord bot, a database, a Docker environment, and (potentially) an open source community. Let's discuss best practices for each one:

1. Discord Bot:

    Modular Design: Write modular, reusable code. Each command, task, or event handler should be in its own function or class. Avoid hardcoding values; make use of constants and configuration files.

    Error Handling: Implement proper error handling. For instance, make sure to catch and handle exceptions in your command functions and tasks.

    Rate Limiting: Be aware of Discord's rate limits and design your bot to respect them.

    Security: Never hardcode sensitive data like your bot token. Instead, use environment variables or secure config files.

    Efficiency: Minimize API calls and database queries where possible. For instance, if you get a list of all chores frequently, consider caching that data and updating the cache only when a chore is added or changed.

    Logging: Implement logging to track the bot's activity and help debug issues.

2. Database:

    Schema Design: Carefully consider your database schema. For a chores bot, you might need tables or nodes for users, chores, and claim events.

    Indexing: Make sure to index your database properly for efficient querying. In Neo4j, this would involve creating appropriate indexes and constraints.

    Connections: Be careful with database connections. Ensure that connections are always closed when no longer needed, and consider using a connection pool.

    Transactions: Use transactions for operations that involve multiple queries or updates. This helps ensure data consistency.

    Backup and Recovery: Ensure that you have a mechanism for backing up and restoring your database. This is particularly important for persistent bots.

3. Docker:

    Dockerfile: Keep your Dockerfile as lean as possible. This not only minimizes build time and image size, but also reduces the attack surface for potential security vulnerabilities.

    Volumes: Use Docker volumes for data persistence. For your project, this would be the data for your Neo4j database.

    Networking: By default, Docker Compose creates a network for your services. Make sure only necessary ports are exposed to the outside.

4. Open Source Project:

    Documentation: Have thorough documentation, including a README that explains what the bot does, how to set it up, and how to contribute to the project.

    Code of Conduct and Contribution Guidelines: Establish a code of conduct for contributors and provide clear contribution guidelines.

    Version Control: Use version control (like Git) effectively. Have a clear commit history, use branches for development, and tags for releases.

    Testing: Implement automated tests to ensure the bot works as expected. This could involve unit tests for individual functions, integration tests for the bot as a whole, or even end-to-end tests involving a Discord server.

    Continuous Integration/Continuous Deployment (CI/CD): Consider setting up a CI/CD pipeline to automate testing and deployment of your bot.