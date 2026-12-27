
# Development Tools

We will use the following tools for all studio projects. Working from a shared set of tools keeps our workflow consistent, makes collaboration between team members easier, and ensures that we can all open, edit, and build on the work of others. All developers are expected to use these tools for studio work. Please ask if you would like to use software that is not listed below. 

## Development Environment

| Tool | Purpose |
|---|---|
| Unity 6000.3.26f1| Our Game engine, where we build scenes, assemble gameplay, test, and create final builds |
| Visual Studio 2026 | Our code editor for writing, testing, and debugging C# scripts |
| GitKraken | Our version control client for tracking changes, managing branches, and merging everyone's work |


We will stay on Unity 6000.3.26f1 for the entire semester, even though newer versions are available. Upgrading in the middle of a project can break scripts, packages, and scenes, and opening a project in different versions can cause problems for the whole team. We are using an LTS (Long-Term Support) version because it focuses on stability and bug fixes instead of new features. Many professional studios do the same, since a reliable engine lets the team focus on making the game.

## Studio Tools

We will also use a few custom tools to help us build our games. Each one is a collection of scripts that we import into Unity. Some of them never become part of the finished game and only make our work in the editor faster and easier.

| Tool | Purpose |
|---|---|
| MVHS Unity Editor Tools | Management and distribution of project assets |
| DebugPhysics | Visualization of Unity physics queries |
| FixedCameraAspectRatio | Maintaining a consistent camera aspect ratio |

**MVHS Unity Editor Tools:** This is our shared toolkit for managing project assets and distributing them to the team. Getting our assets from one place keeps our projects organized and helps everyone work with the same files.

**DebugPhysics:** Physics queries, such as raycasts and overlap checks, are invisible by default, which makes them hard to debug. This tool draws them on screen so we can see where a query goes and what it hits. It is useful for problems like a ground check that fails or an attack that misses its target.

**FixedCameraAspectRatio:** Players will run our games on screens of different shapes and sizes. This tool keeps the camera at a consistent aspect ratio, so the gameplay view and framing stay the same for everyone.


