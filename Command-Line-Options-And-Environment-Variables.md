# JNAerator Files

As the number of arguments needed for a project might quickly grow and produce insane command lines, you might consider putting some or all of your arguments in a `*.jnaerator` file (preferably, `config.jnaerator`).

Please read [[JNAeratorFiles|JNAerator-Files]] for more details about these files, and [[JNAeratorFAQ|FAQ]] for more general questions.

# Syntax

```
java -jar jnaerator.jar options headerFiles dynamicLibrariesFiles
```

# Options

*   **file**

    _Any header (or directory containing headers at any level of hierarchy), shared library, `*.bridgesupport` file or `*.jnaerator` file_

    __file__: OptionalFile

*   **-noComp**

    _(deprecated) Do not compile JNAerated headers. Use `-mode Directory` instead._

*   **-noJar**

    _(deprecated) Do not create an output JAR. Use `-mode Directory` instead._

*   **-noLibBundle**

    _Do not bundle libraries in output JAR_

*   **-h**
*   **-help**

    _Show command line arguments help_

*   **-Dname=value**
*   **-D name value**
*   **-Dname=**
*   **-DmacroName(x, y, z)=macroBody**

    _Define a macro symbol_

    __name__: String<br/>
    __value__: String

*   **-Fpath**
*   **-F path**

    _Add a directory to the frameworks path. See doc of `JNAERATOR_FRAMEWORKS_PATH`_

    __path__: File

*   **-Ipath**
*   **-I path**

    _Add a directory to the include path or include a file. See doc of `JNAERATOR_INCLUDE_PATH`_

    __path__: File

*   **-Mname=value**
*   **-M name value**
*   **-Mname=**

    _Define an implicit macro symbol, as if it were added by the system (won't count as an explicit macro when generating GYP files and other build artifacts)_

     __name__: String<br/>
     __value__: String

*   **-Tname=value**
*   **-T name value**
*   **-Tname=**

    _Define a type symbol

    __name__: String<br/>
    __value__: String

*   **-Uname**
*   **-U name**

    _Undefine a preprocessor symbol after the autoconfiguration phase._

    __name__: String

*   **-addRootDir** path

    _Remove this directory from the path of descendant source files in the generated documentation._

    __path__: ExistingDir

*   **-allowedFileExts** extensions

    _Colon-separated list of file extensions used to restrict files used when recursing on directories, or "`*`" to parse all files (by default = `h:hpp:hxx`)

    __extensions__: String

*   **-arch** archName

    _Define the current architecture for libraries (state variable)_

    __archName__: `linux_x64` | `linux_x86` | `armeabi` | `sunos_x86` | `sunos_sparc` | `darwin_universal` | `win32` | `win64`

*   **-beanStructs**

    _Generate getters and setters for struct fields (**JNA & JNAerator runtimes only**)_

*   **-beautifyNames**

    _Transform C names to Java-looking names : `some_func()` => `someFunc()`_

*   **-bridgeSupportOut** outFile

    _Write the definitions extracted from bridgesupport files in a file (automatically set when ${Verbose} is used)._

    __outFile__: OutputFile

*   **-callbacksInvokeMethodName** methodName

    _Name of the invocation method of callbacks (`apply` by default)_

    __methodName__: String

*   **-choices** choicesFile

    _Read the function alternative choices from a file in the format used by **-choicesOut**._

    __choicesFile__: ExistingFile

*   **-choicesOut** outFile

    _Write the function alternative choices made (automatically set when ${Verbose} is used)._

    __outFile__: OutputFile

*   **-com**

    _Generate Microsoft COM (C++) bindings_.

*   **-convertBodies**

    _Experimental conversion of function bodies to equivalent Java code (**BridJ only**)_.

*   **-defaultLibrary** libName

    _Name of output library for elements declared in files not covered by a ${CurrentLibrary} switch_

    __libName__: String

*   **-dependencies** lib1,lib2

    _Comma-separated list of dependencies for the current library (**BridJ only**)._

    __methodName__: CommaList

*   **-direct**

    _JNAerate libraries that use JNA's faster direct call convention_

*   **-dontCastConstants**

    _Don't cast generated constants_

*   **-emptyStructsAsForwardDecls**

    _Treat empty structs as forward declarations_

*   **-entryClass** entryClassName

    _Generate a class **entryclassName.EntryClassName** that will contain all of the jnaerated libraries instances. User code will just need to static import or derive from this class to access to the instances (has no effect for BridJ runtime)._

    __entryClassName__: String

*   **-extractDeclarations** interfaceSimpleClassName

    _Extract current library's declarations to an interface with the provided simple name (will be in same package as library implementation class); **BridJ-specific**_

    __interfaceSimpleClassName__: String

*   **-extractionOut** outFile

    _Write the symbols extracted from libraries in a file (automatically set when ${Verbose} is used)._

    __outFile__: OutputFile

*   **-f**

    _Force the overwrite of existing files_

*   **-forceNames**

    _Force `@Name` annotations on all supported entities (structs, classes, enums, methods) to allow refactoring of resulting sources (**BridJ-only**)._

*   **-forceStringSignatures**

    _Force String and String.md signatures for `char*` and `char**` params (**JNA runtime only**)._

*   **-fpreprocessed**

    _Consider source files as being already preprocessed (preprocessor won't be run)_

*   **-framework** frameworkName

    _JNAerate a framework using its headers and its `*.bridgesupport` files if available_

    __frameworkName__: String

*   **-frameworksPath** path1:path2...

    _See doc of `JNAERATOR_FRAMEWORKS_PATH`_

    __path1:path2...__: String

*   **-gccLong**

    _Use GCC convention for size of 'long' (4 bytes on 32 bits platforms, 8 bytes on 64 bits platforms)_

*   **-genCPlusPlus**

    **[Experimental, Not working at all]** _Generate C++ classes._

*   **-genPrivateMembers**

    _Generate wrappers for private fields and methods (will be protected and deprecated)._

*   **-gui**

    _Show minimalist progression GUI_

*   **-ifRegexMatch** javaProperty regex thenArg elseArg

    _Conditional evaluation of an argument if a java system property matches a regular expression_

    __javaProperty__: String<br/>
    __regex__: String<br/>
    __thenArg__: String<br/>
    __elseArg__: String

*   **-jar** outFile

    _Jar file where all generated sources and the compiled classes go_

    __outFile__: OutputFile

*   **-libFile** resourceFile

    _Bundle the provided file with the JNAerated JAR so that it is extracted with the library when it is first used._

    __resourceFile__: ExistingFile

*   **-library** libName

    _Define the name of the output library. This is a state parameter, it will affect all files listed after it, until another **-library** switch is provided. It does not affect sources included from a project file (Visual Studio...)._

    _C functions exported in library "test" will end up in class "TestLibrary", for instance. The name of the library is the one fed to JNA to find the shared library, so library "test" must be in "test.dll" on Windows, "libtest.dylib" on Mac OS X and "libtest.so" on other Unices. Note that a special hack is done for library "c" on Windows systems : the output name is set to "msvcrt" instead of "c"._

    __libName__: String

* **-libraryNamingPrefixes** commaSeparatedPrefixes

    _Define prefixes commonly used in the library so that reification of functions is optimal (See **-reification**)_

    __commaSeparatedPrefixes__: String

* **-libraryOverrides** list

    _Comma-separated list of `symbol=library` library overrides (when isolated functions are located in a different library than their surrounding code)._

    __list__: Map

* **-limitComments**

    _Avoid useless comments (source file + line, skipped items...)_

* **-macrosOut** outFile
    _Write the preprocessor macros in a file (automatically set when ${Verbose} is used)._

    __outFile__: OutputFile

* **-mavenArtifactId** artifactId

    _Set artifact id of the generated Maven project_

    __artifactId__: String

* **-mavenGroupId** groupId
    _Set group id of the generated Maven project_

    __groupId__: String

* **-mavenVersion** version

    _Set version of the generated Maven project_

    __version__: String

* **-maxConstrFields** fieldCount

    _Maximum number of fields allowed for structure fields constructors. If a struct has more fields, it will only get a default constructor._

    __fieldCount__: Int

* **-mode** mode

    _Choose the output mode of JNAerator_

    __mode__: `Jar` : JAR with bindings only | `StandaloneJar` : JAR with bindings and runtime dependencies | `Directory` : Bindings sources in simple file hierarchy | `Maven` : Bindings sources in Maven project ready to build | `AutoGeneratedMaven` : Maven project that automatically regenerates its bindings

* **-noAuto**

    _No auto-configuration of preprocessor symbols and paths_

* **-noAutoImport**

    _Don't add import statements automatically to output java source files_

* **-noComments**

    _Don't output any member comment._

* **-noMangling**

    _Don't output any C++ name mangling information (may cause C++-decorated symbols not to be found at execution time)._

* **-noPrimitiveArrays**

    _Never output primitive arrays for function arguments (use NIO buffers instead)_

* **-noRawBindings**

    _Don't generate raw bindings amenable for assembler optimizations._

* **-noStaticInit**

    _Don't generate static init block with `BridJ.register()` call (**BridJ-specific**)_

* **-noStringReturns**

    _Prevent `const char*` and `const wchar_t*` return types from being converted to `String` and `WString`._

* **-nocpp**

    _Do not define the `cplusplus` symbol_

* **-o** outDir

    _Output directory for all artifacts_

    __outDir__: OutputDir

* **-onlineDoc** linkDisplayFormat urlMessageFormat

    _Define a format for online documentation URLs (uses MessageFormat syntax, with arg 0 being the name of the function / structure)._

    __linkDisplayFormat__: MessageFormat<br/>
    __urlMessageFormat__: MessageFormat

* **-optionalFunctions** namePattern

    _Mark functions which name matches the provided regular expression pattern with the `@Optional` annotation (**BridJ-only**)_

    __namePattern__: String

* **-package** forcedPackageName

    _Set the Java package in which all the output will reside (by default, set to the library name)._

    __forcedPackageName__: String

* **-parseInOnePiece**

    _Doesn't split the pre-processor output into multiple smaller parts and parse everything as it should (in theory everything should be parsed in one chunk, but in practice this means errors are not isolated from the rest of the parsing)_

* **-preferJavac**

    _Use Sun's Javac compiler instead of Eclipse's ecj, if possible_

* **-preprocessingOut** outFile

    _Write the preprocessor output in a file (automatically set when ${Verbose} is used)._

    __outFile__: OutputFile

* **-project** solutionFile "Config|Platform"

    _Read Visual Studio 2008 project or solution file and use the configuration specified (e.g. "Release|Win32")._

    __solutionFile__: ExistingFile<br/>
    __`Config`|`Platform`__: String

* **-publicRawBindings**

    _Make raw bindings public._

* **-reification**

    _Automatically create OO shortcuts for functions that look like methods (`typedPtr.someFunc()` for `someFunc(typedPtr)`)_

* **-removeInlineAsm**

    _Remove inline asm from preprocessed source, useful when its unsupported syntax makes parsing to fail._

* **-root**
* **-rootPackage**

    _Define the root package for all output classes_

    __package__: String

* **-runtime** enum

    _Choose target runtime library between JNA, JNAerator (based on JNA), BridJ (faster runtime that supports C++), NodeJS (experimental native library bindings for node.js) (default: BridJ (faster runtime that supports C++))._

    __enum__: `JNA` | `JNAerator` (based on JNA) | `BridJ` (faster runtime that supports C++) | `NodeJS` (experimental native library bindings for node.js)

* **-scalaOut** outDir

    _Experimental Output Scala wrappers (callbacks implicits...)_

    __outDir__: OutputDir

* **-scalaStructSetters**

    *Generate Scala-style setters for BridJ structs (with a name like `fieldName_$eq`)*

* **-scanSymbols**

    _Extract, unmangle and parse the symbols all listed shared libraries_

* **-sizeAsLong**

    _Treat `size_t` and `ptrdiff_t` values as `long` values. **ONLY HERE FOR COMPATIBILITY WITH PREVIOUS VERSIONS, WILL EVENTUALLY BE REMOVED**._

* **-skipDeprecated**

    _Don't generate members that would be tagged as `@Deprecated`_

* **-skipEnums** namePattern

    _Skip enumerations which name matches the provided regular expression pattern_

    __namePattern__: String

* **-skipFunctions** namePattern

    _Skip functions which name matches the provided regular expression pattern_

    __namePattern__: String

* **-skipIncludedFrameworks**

    _Skip Included Frameworks_

* **-skipLibraryInstance**

    _Skip library instance declarations_

* **-skipStructs** namePattern

    _Skip structs and classes which name matches the provided regular expression pattern_

    __namePattern__: String

* **-structsInLibrary**

    _Force structs to be JNAerated as inner classes of their declaring libraries (otherwise, each top-level structure is defined as a top-level class in its library's package)_

* **-studio**

    _Launch JNAeratorStudio_

* **-synchronized**

    _Generate synchronized native methods_

* **-v**
* **-verbose**

    _Verbose output (both console and files)_

* **-wcharAsShort**

    _Force treatment of `wchar_t` as `short` (`char` by default)_

* **-wikiHelp**

    _Output a wiki-friendly help_

* **@path**
* **@ path**

    _Read command-line arguments from a file. File may contain multiple lines (those beginning with "//" will be skipped), file wildcards will be resolved within the file content, as well as variables substitutions : `$(someEnvOrJavaVarName)`, with `$(DIR)`` being the parent directory of the current arguments file._

    __path__: ExistingFile

# Environment Variables

All of these variables may be overridden by setting the environment variable (`set VAR=value` on Windows, `export VAR=value` on most unices) or through Java properties (`java -DVAR=value -jar jnaerator.jar ...`).

*   VISUAL_STUDIO_HOME = `C:\Program Files\Microsoft Visual Studio 9.0`
*   WINDOWS_SDK_HOME `C:\Program Files\Microsoft SDKs\Windows\v6.0A`
*   VISUAL_STUDIO_INCLUDES = `%VISUAL_STUDIO_HOME%;%WINDOWS_SDK_HOME%`
*   JNAERATOR_INCLUDE_PATH : has the following platform-dependent default values :

    *   Windows : uses `%VISUAL_STUDIO_INCLUDES%`
    *   Mac OS X : `/Developer/SDKs/MacOSX10.4u.sdk/usr/include:.`
    *   Current dir on any other platform
*   JNAERATOR_FRAMEWORKS_PATH is only set on Mac OS X : `/System/Library/Frameworks/CoreServices.framework/Versions/Current/Frameworks:\ /System/Library/Frameworks/ApplicationServices.framework/Versions/Current/Frameworks:\ /System/Library/Frameworks:\ /Library/Frameworks:\ ~/Library/Frameworks`

*   library.Xxx (Java property) or XXX_LIBRARY (env. variable) : path to the binary of library Xxx.