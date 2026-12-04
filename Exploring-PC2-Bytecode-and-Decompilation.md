# Exploring PC² bytecode: from a JAR to a contest automation tool

PC² handles the unglamorous but important parts of a programming contest: accounts, problems, test data, judging, and the contest clock. pc2lib2 wraps some of that functionality so a contest can be configured through Java code or a script.

The interesting question is how to find the right entry points inside PC². A method called `addProblem` sounds promising, but what needs to be initialized before it can work? Where does the contest live on disk? Which changes only affect memory, and which actually get saved?

This walkthrough starts with **PC²’s compiled `lib/pc2.jar`**, opens it in **Bytecode Viewer**, and follows the implementation into the APIs used by pc2lib2. The screenshots show actual Bytecode Viewer output, with **FernFlower decompiled Java on the left and the Bytecode Disassembler on the right**.

PC² is an open-source project. Decompilation is useful here because it lets us inspect the specific binary bundled with pc2lib2. This is a repeatable investigation of that snapshot, not a claim that the original source was unavailable or that these screenshots document the project's original development session.

## 1. Identify the binary before reading code

A JAR is an archive. Start by listing its contents rather than launching it:

```sh
jar tf lib/pc2.jar
unzip -p lib/pc2.jar META-INF/MANIFEST.MF
shasum -a 256 lib/pc2.jar
```

The bundled JAR inspected here contains **2,579 class files**. Its manifest identifies PC² **9.10.0**, implementation **7065**, built **December 12, 2024**. Its SHA-256 is:

```text
f3978bb23b0568d28fcff721ffa9f8834611bd734833f65260f4f8be71b034bb
```

These details matter: internal APIs can change between builds, so the findings below belong to this binary. The header of `InternalController.class` begins with `CA FE BA BE 00 00 00 34`: the class-file magic, minor version 0, and major version 52, corresponding to Java 8. See the [JVM class-file specification](https://docs.oracle.com/javase/specs/jvms/se8/html/jvms-4.html#jvms-4.1).

The package names already give us a map:

```text
edu/csus/ecs/pc2/
  api/                 public-facing API classes
  core/                controller and supporting services
  core/model/          contest, problems, accounts, and configuration
  core/security/       protected storage
  profile/             profile management
  ui/                  application UI
```

## 2. Open the JAR in Bytecode Viewer

Download [Bytecode Viewer from its official releases](https://github.com/Konloch/bytecode-viewer/releases). This walkthrough uses **2.13.2**. Open the JAR through **File → Add**, or pass it when starting the application:

```sh
java -jar Bytecode-Viewer-2.13.2.jar lib/pc2.jar
```

Under **View**, select **FernFlower** for one pane and **Bytecode** for the other. Open `edu/csus/ecs/pc2/core/InternalController.class`. The file search is a convenient way to find a class; make sure you choose the implementation rather than `IInternalController`, its interface.

![PC² InternalController opened in Bytecode Viewer, showing package imports and class metadata](https://raw.githubusercontent.com/wiki/lingfeishengtian/pc2lib2/assets/pc2-bytecode/01-controller-overview.png)

*The full JAR view reveals package and class names. The bytecode pane preserves the class version, source filename, fields, and referenced types.*

For the close-up screenshots below, the three relevant `.class` files were extracted unchanged from the JAR and opened individually. This avoids a macOS accessibility issue encountered while navigating the large package tree. To reproduce that focused view, run these commands from the pc2lib2 repository root:

```sh
mkdir -p pc2-inspection
cd pc2-inspection
jar xf ../lib/pc2.jar \
  edu/csus/ecs/pc2/core/InternalController.class \
  edu/csus/ecs/pc2/core/model/InternalContest.class \
  edu/csus/ecs/pc2/profile/ProfileManager.class
```

Open those files in Bytecode Viewer. Extraction changes their location, not their contents; no PC² code needs to execute for this inspection.

## 3. Read the bytecode as evidence, and Java as an interpretation

Java class files retain class names, method descriptors, field references, string constants, and executable instructions. This binary also contains local-variable metadata. That gives a decompiler much more structure to work with than an unannotated stream of machine instructions.

The two views answer different questions:

- **Bytecode:** what instructions and referenced methods are actually in the class?
- **Decompiled Java:** what readable Java control flow could express those instructions?

Decompiled Java is reconstructed source. It does not restore comments, original formatting, or necessarily the exact variable names and control structures. Bytecode Viewer’s side-by-side layout lets us check an interpretation instead of trusting its appearance.

An independent check is the JDK’s [javap disassembler](https://docs.oracle.com/en/java/javase/21/docs/specs/man/javap.html):

```sh
javap -classpath lib/pc2.jar -p -c -l \
  edu.csus.ecs.pc2.core.InternalController
```

Here, `-p` includes private members, `-c` prints instructions, and `-l` prints line and local-variable tables. Bytecode Viewer's disassembler uses its own presentation, including named labels and instruction blocks; those labels are display notation, not Java statements.

## 4. Follow the controller into server initialization

Start with a concrete goal: load a contest without driving the PC² GUI. `InternalController` is a useful lead because it connects the contest model to storage and startup behavior. Search both panes for `initializeServer`.

![The initializeServer method in FernFlower and the Bytecode Viewer disassembler](https://raw.githubusercontent.com/wiki/lingfeishengtian/pc2lib2/assets/pc2-bytecode/02-initialize-server.png)

*The method signature survives in the bytecode. The Java view turns its tests and branches into a readable initialization sequence.*

Inside this method, we can follow calls that:

1. Establish a site number for a contest with no sites.
2. Check whether a contest password is present; the GUI and non-GUI paths handle a missing password differently.
3. Resolve a profile database directory named `db.<siteNumber>`.
4. Construct `FileSecurity`, attach it as storage, and verify the supplied password.
5. Read configuration from disk, or initialize defaults when no configuration was loaded.

![PC² storage setup and password verification shown beside their bytecode](https://raw.githubusercontent.com/wiki/lingfeishengtian/pc2lib2/assets/pc2-bytecode/03-storage-and-password.png)

*Follow `FileSecurity`, `initializeStorage`, and `verifyPassword`. These calls explain why a new contest object alone is not the same as a loaded contest.*

A useful caution appears in the Java view: FernFlower reuses the variable name `password` for the string returned by `getBaseProfileDirectoryName("db." + siteNumber)`. That value is being passed to the `FileSecurity` constructor as a path. The actual credential comes from `inContest.getContestPassword()` and is passed to `verifyPassword`.

Treat the data flow as the evidence. An attractive variable name is not proof of what a value means.

This connects directly to [pc2lib2’s ContestInstance](https://github.com/lingfeishengtian/pc2lib2/blob/5f5ad583868a7686df910b3eee050c01dc626dcc/src/main/java/com/lingfeishengtian/core/ContestInstance.java):

```java
contest = new InternalContest();
contest.setContestPassword(contestPasscode);
controller = new InternalController(contest);
controller.setHaltOnFatalError(false);
controller.setUsingGUI(false);
controller.setContactingRemoteServer(false);
contest.setClientId(new ClientId(1, ClientType.Type.SERVER, 0));
```

These are excerpts from the wrapper’s setup, not a complete standalone startup program. Its constructor also configures logging and profiles. `startDataViewing()` then calls:

```java
controller.initializeServer(contest);
```

That ordering now has an explanation: the wrapper supplies context and a password before entering the initialization path that attaches storage and loads contest configuration. Disabling the GUI selects the non-interactive path; it does not bypass the password check.

## 5. Profiles explain the filesystem layout

Next, follow `ProfileManager.createProfilesPathandFiles`. The name is unusually specific, which makes it a good search target.

![ProfileManager creates profile and database directories and saves the protected key](https://raw.githubusercontent.com/wiki/lingfeishengtian/pc2lib2/assets/pc2-bytecode/04-profile-creation.png)

*The Java view exposes the directory-creation conditions; the bytecode view shows the corresponding calls and return paths.*

The method reads the profile path, creates it when it is not already a directory, creates a `db.<siteNumber>` subdirectory, and calls `FileSecurity.saveSecretKey(password.toCharArray())`. If the profile directory already exists, it returns `false` rather than following that creation branch.

This distinction is easy to miss if you only read the method name. “Create profile files” is conditional behavior, not a guarantee that it will repair or recreate every file in an existing directory.

In [ProfileUtils](https://github.com/lingfeishengtian/pc2lib2/blob/5f5ad583868a7686df910b3eee050c01dc626dcc/src/main/java/com/lingfeishengtian/utils/ProfileUtils.java), pc2lib2 either loads the default profile through `profiles.properties` or creates a new profile and stores the profile index. It also temporarily prefixes profile paths with the installation directory while creating files, then restores the relative path before storing the index.

The resulting picture is more useful than a list of method names: the profile index, a profile directory, its site-specific database, and the controller’s storage initialization all participate in loading a contest.

## 6. Adding a problem involves more than a title

Now inspect the two-argument overload:

```java
InternalContest.addProblem(Problem problem, ProblemDataFiles problemDataFiles)
```

![InternalContest adds a problem, optional data files, and a notification event](https://raw.githubusercontent.com/wiki/lingfeishengtian/pc2lib2/assets/pc2-bytecode/05-add-problem.png)

*The `ifnull` branch in the disassembler corresponds to the Java check for optional problem data. The remaining calls show that insertion also emits a problem event.*

The implementation adds the problem to its display list and problem list, conditionally adds `ProblemDataFiles`, constructs a `ProblemEvent` with action `ADDED`, and notifies problem listeners.

A small bytecode fragment illustrates how the Java condition is reconstructed:

```text
aload 2
ifnull L4

aload 0
getfield ...problemDataFilesList
aload 2
invokevirtual ...ProblemDataFilesList.add(...)
```

*Excerpt from Bytecode Viewer, with long owner names shortened for readability.*

`aload 2` places the second parameter on the operand stack. `ifnull` skips the insertion when that reference is null. In the other branch, `aload 0` loads `this`, `getfield` retrieves the data-file list, and the method call adds the supplied data object. These instructions support the reconstructed `if (problemDataFiles != null)` block.

pc2lib2’s [DefaultProblem](https://github.com/lingfeishengtian/pc2lib2/blob/5f5ad583868a7686df910b3eee050c01dc626dcc/src/main/java/com/lingfeishengtian/core/DefaultProblem.java) builds the two objects that this API expects: a configured `Problem` and its `ProblemDataFiles`. It sets judge input and answer files and records test-case filenames. The wrapper’s `ContestInstance.addProblem()` then calls the internal model API, copies the test data into `problemData/<testCaseName>`, and updates auto-judge settings.

This is the bridge from exploration to implementation: once the internal object relationships are understood, a higher-level method can coordinate the repetitive work.

## 7. Find the save boundary

The next question is whether adding a problem is enough to persist the change. Search for `storeConfiguration` in `InternalContest`.

![Configuration persistence in Java and bytecode, including storage initialization below](https://raw.githubusercontent.com/wiki/lingfeishengtian/pc2lib2/assets/pc2-bytecode/06-configuration-persistence.png)

*This short method is a particularly clear example of turning stack operations back into a Java expression.*

The Java view is effectively:

```java
return this.configurationIO.store(this, log);
```

The bytecode loads `this`, reads `configurationIO`, loads `this` again as the contest argument, loads `log`, invokes `ConfigurationIO.store`, and returns its boolean result with `ireturn`.

Nearby, `setStorage` constructs `ConfigurationIO` from the storage object. Together, these methods connect the earlier initialization work to the later save operation:

```text
initializeServer
  → initializeStorage
    → InternalContest.setStorage
      → new ConfigurationIO(storage)

modify the contest model
  → InternalContest.storeConfiguration
    → ConfigurationIO.store
```

The inspected `addProblem` method does not itself call `storeConfiguration`. pc2lib2 therefore exposes `saveContest()` as a separate operation. That method also switches the profile path back to its stored relative form for the save and restores the absolute form afterward.

## 8. What the investigation gives us

The useful result is a lifecycle, not just recovered Java files:

| Step | PC² entry points | pc2lib2 connection |
| --- | --- | --- |
| Build context | `InternalContest`, `InternalController` | `ContestInstance` constructor |
| Resolve profiles | `ProfileManager` | `ProfileUtils` |
| Load storage and configuration | `initializeServer`, `setStorage` | `startDataViewing()` |
| Configure problems and test data | `Problem`, `ProblemDataFiles`, `addProblem` | `DefaultProblem`, `addProblem()` |
| Persist changes | `storeConfiguration` | `saveContest()` |

This walkthrough verifies those relationships through static inspection. It does not claim to have run a live contest or validated every PC² API. The reconstructed code is a guide to behavior; a separate test against a disposable contest would be the next step for validating a change to the wrapper.

## Tools and source references

- [Bytecode Viewer 2.13.2 release](https://github.com/Konloch/bytecode-viewer/releases/tag/v2.13.2): the application used for the screenshots.
- [Bytecode Viewer source](https://github.com/Konloch/bytecode-viewer): decompiler and disassembler options.
- [JVM class-file specification](https://docs.oracle.com/javase/specs/jvms/se8/html/jvms-4.html): the structure and metadata of the inspected classes.
- [javap documentation](https://docs.oracle.com/en/java/javase/21/docs/specs/man/javap.html): independent disassembly commands.
- [pc2lib2 source snapshot](https://github.com/lingfeishengtian/pc2lib2/tree/5f5ad583868a7686df910b3eee050c01dc626dcc): the wrapper code used for the comparisons.
