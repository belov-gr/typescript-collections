# CLAUDE.md - TypeScript Collections Library

## Repository Overview

**typescript-collections** is a complete, fully-tested data structure library written in TypeScript. It provides type-safe implementations of common data structures using TypeScript Generics (requires TypeScript 0.9+).

**Key Characteristics:**
- Single-file library (`collections.ts`)
- No external runtime dependencies
- Browser and Node.js compatible
- Based on the JavaScript [buckets](https://github.com/mauriciosantos/buckets) library
- Licensed under MIT

## Project Structure

```
typescript-collections/
├── collections.ts          # Main library source (TypeScript)
├── collections.js          # Compiled JavaScript output
├── README.md              # User-facing documentation
├── build.bat              # Build script (runs: tsc collections.ts)
├── demo/                  # Visual Studio demo project
│   └── CollectionsDemo/
│       ├── app.ts         # Demo application
│       └── index.htm      # Demo HTML page
├── test/                  # Jasmine test suite
│   ├── runTests.html      # Test runner
│   ├── *Test.js           # Test files for each data structure
│   └── ...
├── util/                  # Utility scripts
│   ├── generateDocs.py    # JSDoc documentation generator
│   └── minify.py          # Minification script
├── lib/                   # Third-party libraries
│   ├── jasmine-1.1.0/     # Testing framework
│   └── jsdoc-toolkit/     # Documentation generator
├── doc/                   # Generated documentation
└── nuget/                 # NuGet package files
```

## Architecture & Design Patterns

### Module Organization

All code is contained in a single TypeScript module:

```typescript
module collections {
    // All data structures and utilities
}
```

### Type Safety with Generics

Every data structure uses TypeScript generics for type safety:

```typescript
var set = new collections.Set<number>();
set.add(123);        // OK
set.add("string");   // Compile error - type mismatch
```

### Key Interfaces

The library defines several important function interfaces:

1. **ICompareFunction<T>**: Comparison for ordering
   - Returns: `<0` (a < b), `0` (equal), `>0` (a > b)

2. **IEqualsFunction<T>**: Equality checking
   - Returns: `true` if equal, `false` otherwise

3. **ILoopFunction<T>**: Iteration callbacks
   - Returns: `false` to break iteration, `true` to continue

### Equality and Hashing Strategy

**Critical Concept**: JavaScript only allows strings as object keys. Therefore:

- All data structures that use hashing (Dictionary, Set, Bag) rely on `toString()` methods
- Custom objects **must** provide appropriate `toString()` implementations
- The `toStrFunction` parameter allows custom string conversion

Example:
```typescript
class Person {
    constructor(public name: string, public year: number) {}
    toString() {
        return this.name + "-" + this.year;  // Creates unique key
    }
}
```

## Data Structures Implemented

### Core Data Structures

| Structure | Class | Key Features |
|-----------|-------|--------------|
| Linked List | `LinkedList<T>` | Doubly-linked, O(1) add/remove at ends |
| Dictionary | `Dictionary<K,V>` | Hash-based key-value map |
| Multi Dictionary | `MultiDictionary<K,V>` | Multiple values per key, optional duplicates |
| Binary Search Tree | `BSTree<T>` | Self-balancing BST with traversals |
| Stack | `Stack<T>` | LIFO, backed by LinkedList |
| Queue | `Queue<T>` | FIFO, backed by LinkedList |
| Set | `Set<T>` | No duplicates, set operations (union, intersection, difference) |
| Bag | `Bag<T>` | Multiset allowing duplicates with count tracking |
| Binary Heap | `Heap<T>` | Min-heap by default, array-based |
| Priority Queue | `PriorityQueue<T>` | Max-heap wrapper around Heap |

### Utility Module

`collections.arrays` - Array manipulation functions:
- `indexOf`, `lastIndexOf`, `contains`
- `remove`, `frequency`, `equals`
- `copy`, `swap`, `forEach`

### Helper Functions

- `defaultCompare<T>`: Default comparison using `<`, `===`, `>`
- `defaultEquals<T>`: Default equality using `===`
- `defaultToString`: Handles null, undefined, and object conversion
- `makeString<T>`: Joins object properties for toString implementation
- `reverseCompareFunction<T>`: Inverts comparison order
- `compareToEquals<T>`: Converts compare function to equals function

## Development Workflow

### Building

**Command:**
```bash
tsc collections.ts
```

This generates `collections.js` from `collections.ts`.

**Requirements:**
- TypeScript 0.9.5.0 or higher
- Note: This is a very old TypeScript version; modern versions should also work

### Testing

**Framework**: Jasmine 1.1.0

**Running Tests:**
1. Build the project first: `tsc collections.ts`
2. Open `test/runTests.html` in a browser
3. All tests run automatically

**Test Files:**
- `arraysTest.js` - Array utilities
- `bagTest.js` - Bag multiset
- `bsTreeTest.js` - Binary search tree
- `dictionaryTest.js` - Dictionary
- `heapTest.js` - Binary heap
- `linkedListTest.js` - Linked list
- `multiDictionaryTest.js` - Multi dictionary
- `priorityQueueTest.js` - Priority queue
- `queueTest.js` - Queue
- `setTest.js` - Set
- `stackTest.js` - Stack

**Test Pattern:**
```javascript
describe('DataStructureName', function() {
    var ds = null;

    it('Does something', function() {
        ds = new collections.DataStructure();
        expect(ds.method()).toEqual(expectedValue);
    });
});
```

### Documentation Generation

**Tool**: JSDoc Toolkit (Java-based)

**Command:**
```bash
cd util
python generateDocs.py
```

**Requirements:**
- Java 1.5+
- Python (for running the script)
- Generates HTML docs in `doc/` directory

## Code Conventions

### Naming Conventions

- **Classes**: PascalCase (e.g., `LinkedList`, `BSTree`)
- **Interfaces**: PascalCase with `I` prefix (e.g., `ICompareFunction`, `ILinkedListNode`)
- **Public methods**: camelCase (e.g., `add`, `remove`, `getValue`)
- **Private methods**: camelCase with `private` modifier
- **Private fields**: camelCase with `private` modifier

### TypeScript Patterns

1. **Module Pattern**: Everything in `module collections { }`
2. **Generics**: All data structures are generic (`<T>`, `<K,V>`)
3. **Interfaces for internal structures**: `ILinkedListNode<T>`, `IDictionaryPair<K,V>`, `BSTreeNode<T>`
4. **Optional parameters**: Use `?` for optional parameters and `=` for defaults

### Documentation Style

Uses JSDoc-style comments:
```typescript
/**
 * Brief description.
 * @class Detailed description
 * @constructor
 * @param {type} paramName description
 * @return {type} description
 */
```

### Common Implementation Patterns

1. **Undefined checks**: Always check with `collections.isUndefined()`
2. **Size tracking**: Most structures maintain an `nElements` counter
3. **Function parameters**: Accept custom compare/equals/toString functions
4. **Iteration**: Provide `forEach` methods that can be broken by returning `false`

## Key Implementation Details

### Dictionary/Set/Bag Storage

These use a plain JavaScript object as a hash table:
```typescript
private table: { [key: string]: IDictionaryPair<K, V> };
```

Keys are converted to strings using `toStrFunction` parameter.

### LinkedList Structure

Maintains both `firstNode` and `lastNode` pointers for O(1) operations at both ends.

### Binary Search Tree

- Stores parent pointers for efficient traversal
- Supports: inorder, preorder, postorder, level-order traversal
- Uses the transplant pattern for node removal

### Heap Implementation

- Array-based binary heap
- Default is min-heap (smallest element at root)
- Use `reverseCompareFunction` for max-heap behavior
- Parent at index `i`, children at `2i+1` and `2i+2`

### Stack and Queue

Both are thin wrappers around `LinkedList<T>`:
- Stack: add/remove at index 0 (head)
- Queue: add at end, remove at head

## Working with Custom Objects

### Requirements

1. **For Dictionary/Set/Bag keys**: Provide `toStrFunction` or override `toString()`
2. **For sorted structures (BSTree, Heap, PriorityQueue)**: Provide `compareFunction`
3. **For equality checks**: Optionally provide `equalsFunction`

### Example with All Custom Functions

```typescript
class Car {
    constructor(public make: string, public year: number) {}

    toString() {
        return this.make + "-" + this.year;
    }
}

function carCompare(a: Car, b: Car): number {
    if (a.year !== b.year) return a.year - b.year;
    return a.make.localeCompare(b.make);
}

function carEquals(a: Car, b: Car): boolean {
    return a.make === b.make && a.year === b.year;
}

// Usage
var dict = new collections.Dictionary<Car, string>();
var tree = new collections.BSTree<Car>(carCompare);
```

## Testing Guidelines for AI Assistants

### When Adding New Features

1. **Always compile first**: Run `tsc collections.ts`
2. **Write Jasmine tests**: Follow existing test patterns
3. **Test in browser**: Open `test/runTests.html`
4. **Check all existing tests pass**: Don't break existing functionality

### When Modifying Existing Code

1. **Preserve backward compatibility**: This is a library used by others
2. **Maintain type safety**: Don't weaken type constraints
3. **Keep the single-file structure**: Everything stays in `collections.ts`
4. **Update JSDoc comments**: Keep documentation current

### Common Pitfalls to Avoid

1. **Don't assume `===` works for all objects**: Use provided equals functions
2. **Don't forget undefined checks**: Use `collections.isUndefined()`
3. **Don't break the module pattern**: Everything in `module collections`
4. **Don't add external dependencies**: This is a zero-dependency library
5. **Don't use modern TypeScript features incompatible with 0.9**: Stay compatible

## Git Workflow

### Current Branch Context

- Working branch: `claude/claude-md-mi3gl6la9vnlublc-015cCzKaRVPLCEEMVXvJFv9t`
- This is a feature branch for AI-assisted development

### Commit Message Style

Based on git history:
```
<type>: <description>

Examples:
- "minor rename and verified that it compiles with tsc 0.9.5.0"
- "Refactor IDicitionaryPair to IDictionaryPair"
- "Remove unused code & simplified expression"
```

### Development Best Practices

1. **Always verify compilation**: TypeScript must compile without errors
2. **Run tests before committing**: Use `test/runTests.html`
3. **Keep commits focused**: One logical change per commit
4. **Document breaking changes**: Especially important for a library

## File Patterns to Ignore

Per `.gitignore`:
- `.idea/` - IDE files
- `*.js.map` - Source maps
- `demo/packages/` - NuGet packages
- `demo/CollectionsDemo/obj/Debug/` - Build artifacts
- `demo/CollectionsDemo/collections.js` - Generated file

## Platform Support

**Target Platforms:**
- Every desktop and mobile browser (including IE6)
- Node.js
- Any JavaScript runtime

**Philosophy**: If it supports JavaScript, it should support this library.

## Important Notes for AI Assistants

1. **This is a legacy TypeScript project** (TS 0.9 era) - avoid suggesting modern TS features
2. **Single responsibility**: This is purely a data structures library, don't add unrelated features
3. **No breaking changes without discussion**: This library may have existing users
4. **Preserve the educational value**: Code should be readable and well-documented
5. **Testing is mandatory**: All changes must include tests
6. **Browser compatibility matters**: Don't use Node.js-only features

## Quick Reference

### Adding a New Data Structure

1. Define the class in `collections.ts` inside the `collections` module
2. Use generics for type parameters
3. Implement standard methods: `add`, `remove`, `contains`, `size`, `isEmpty`, `clear`, `forEach`
4. Add JSDoc comments for all public methods
5. Create corresponding test file in `test/`
6. Add test script to `test/runTests.html`
7. Update this CLAUDE.md if architectural patterns change

### Debugging Issues

1. Check TypeScript compilation errors first
2. Open browser console when running tests
3. Use `console.log` in test files (they run in browser)
4. Verify `toString()` methods for custom objects
5. Check that compare/equals functions are provided when needed

## Related Resources

- **Original JavaScript library**: [buckets](https://github.com/mauriciosantos/buckets)
- **NuGet package**: http://www.nuget.org/packages/typescript.collections/
- **TypeScript Documentation**: Note this project uses TS 0.9, modern docs may not apply

---

**Last Updated**: 2025-11-17
**For**: AI Assistant Code Development
**Maintainer**: See README.md for contact information
