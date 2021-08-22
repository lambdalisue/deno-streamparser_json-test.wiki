Welcome to the deno-streamparser_json-test wiki!

### Windows

```
PS Microsoft.PowerShell.Core\FileSystem::\\Mac\Home\ghq\github.com\lambdalisue\deno-streamparser_json-test> deno run gen.ts | deno run test.ts
Check file://mac/Home/ghq/github.com/lambdalisue/deno-streamparser_json-test/test.ts
Uint8Array(8192) [
   91,  34, 120, 120, 120, 120, 120, 120, 120, 120, 120, 120,
  120, 120, 120, 120, 120, 120, 120, 120, 120, 120, 120, 120,
  120, 120, 120, 120, 120, 120, 120, 120, 120, 120, 120, 120,
  120, 120, 120, 120, 120, 120, 120, 120, 120, 120, 120, 120,
  120, 120, 120, 120, 120, 120, 120, 120, 120, 120, 120, 120,
  120, 120, 120, 120, 120, 120, 120, 120, 120, 120, 120, 120,
  120, 120, 120, 120, 120, 120, 120, 120, 120, 120, 120, 120,
  120, 120, 120, 120, 120, 120, 120, 120, 120, 120, 120, 120,
  120, 120, 120, 120,
  ... 8092 more items
]
Uint8Array(8192) [
  120, 120, 120, 120, 120, 120, 120, 120, 120, 120, 120, 120,
  120, 120, 120, 120, 120, 120, 120, 120, 120, 120, 120, 120,
  120, 120, 120, 120, 120, 120, 120, 120, 120, 120, 120, 120,
  120, 120, 120, 120, 120, 120, 120, 120, 120, 120, 120, 120,
  120, 120, 120, 120, 120, 120, 120, 120, 120, 120, 120, 120,
  120, 120, 120, 120, 120, 120, 120, 120, 120, 120, 120, 120,
  120, 120, 120, 120, 120, 120, 120, 120, 120, 120, 120, 120,
  120, 120, 120, 120, 120, 120, 120, 120, 120, 120, 120, 120,
  120, 120, 120, 120,
  ... 8092 more items
]
Uint8Array(2) [ 13, 10 ]
" at position "0" in state STRING_DEFAULTected "
      this.error(new TokenizerError(
                 ^
    at Tokenizer.write (https://deno.land/x/streamparser_json@v0.0.5/tokenizer.ts:503:18)
    at JSONParser.write (https://deno.land/x/streamparser_json@v0.0.5/jsonparse.ts:18:22)
    at file://mac/Home/ghq/github.com/lambdalisue/deno-streamparser_json-test/test.ts:13:10
```

### macOS

```
deno run gen.ts | deno run test.ts                                                                                                             main  ...hub.com/lambdalisue/deno-streamparser_json-test
Check file:///Users/alisue/ghq/github.com/lambdalisue/deno-streamparser_json-test/gen.ts
Check file:///Users/alisue/ghq/github.com/lambdalisue/deno-streamparser_json-test/test.ts
Uint8Array(16384) [
   91,  34, 120, 120, 120, 120, 120, 120, 120, 120, 120, 120,
  120, 120, 120, 120, 120, 120, 120, 120, 120, 120, 120, 120,
  120, 120, 120, 120, 120, 120, 120, 120, 120, 120, 120, 120,
  120, 120, 120, 120, 120, 120, 120, 120, 120, 120, 120, 120,
  120, 120, 120, 120, 120, 120, 120, 120, 120, 120, 120, 120,
  120, 120, 120, 120, 120, 120, 120, 120, 120, 120, 120, 120,
  120, 120, 120, 120, 120, 120, 120, 120, 120, 120, 120, 120,
  120, 120, 120, 120, 120, 120, 120, 120, 120, 120, 120, 120,
  120, 120, 120, 120,
  ... 16284 more items
]
```