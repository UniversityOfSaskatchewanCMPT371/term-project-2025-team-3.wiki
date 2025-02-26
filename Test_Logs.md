**Detailed Test log for all the tests running together**:

  FAIL  controllers/__tests__/vaccineDataController.test.ts
  ● Console

    console.log
      Calling updateVaccines...

      at Object.log (controllers/__tests__/vaccineDataController.test.ts:44:13)

    console.log
      Before calling updateVaccineList

      at Object.log (controllers/__tests__/vaccineDataController.test.ts:62:13)

    console.log
      vaccineListUpToDate returned: true

      at VaccineDataController.log (controllers/vaccineDataController.ts:25:17)

    console.log
      Mock updateVaccineList call count: 0

      at Object.log (controllers/__tests__/vaccineDataController.test.ts:68:13)

    console.log
      Result of updateVaccines: true

      at Object.log (controllers/__tests__/vaccineDataController.test.ts:70:13)

    console.log
      Calling updateVaccines (error handling)...

      at Object.log (controllers/__tests__/vaccineDataController.test.ts:81:13)

    console.log
      Before calling updateVaccines (error handling)

      at Object.log (controllers/__tests__/vaccineDataController.test.ts:92:13)

    console.log
      vaccineListUpToDate returned: true

      at VaccineDataController.log (controllers/vaccineDataController.ts:25:17)

    console.log
      Result of updateVaccines (error handling): true

      at Object.log (controllers/__tests__/vaccineDataController.test.ts:97:13)

  ● VaccineDataController › should return true if the vaccine list is updated

    expect(jest.fn()).toHaveBeenCalled()

    Expected number of calls: >= 1
    Received number of calls:    0

      72 |
      73 |     expect(result).toBe(true);
    > 74 |     expect(mockVaccineDataService.vaccineListUpToDate).toHaveBeenCalled();
         |                                                        ^
      75 |     expect(mockVaccineDataService.updateVaccineList).toHaveBeenCalled();
      76 |     expect(mockVaccineDataService.downloadVaccinePDF).toHaveBeenCalled();
      77 |     expect(mockVaccineDataService.updateLocalPDFFilenames).toHaveBeenCalled();

      at Object.toHaveBeenCalled (controllers/__tests__/vaccineDataController.test.ts:74:56)
      at asyncGeneratorStep (node_modules/@babel/runtime/helpers/asyncToGenerator.js:3:17)
      at asyncGeneratorStep (node_modules/@babel/runtime/helpers/asyncToGenerator.js:17:9)

 FAIL  app/__tests__/index.test.tsx
  ● Test suite failed to run

    Jest encountered an unexpected token

    Jest failed to parse a file. This happens e.g. when your code or its dependencies use non-standard JavaScript syntax, or when Jest is not configured to support such syntax.

    Out of the box Jest supports Babel, which will be used to transform your files into valid JS based on your Babel configuration.

    By default "node_modules" folder is ignored by transformers.

    Here's what you can do:
     • If you are trying to use ECMAScript Modules, see https://jestjs.io/docs/ecmascript-modules for how to enable it.
     • If you are trying to use TypeScript, see https://jestjs.io/docs/getting-started#using-typescript
     • To have some of your "node_modules" files transformed, you can specify a custom "transformIgnorePatterns" in your config.
     • If you need a custom transformation specify a "transform" option in your config.
     • If you simply want to mock your non-JS modules (e.g. binary assets) you can stub them out with the "moduleNameMapper" config option.

    You'll find more details and examples of these config options in the docs:
    https://jestjs.io/docs/configuration
    For information about custom transformations, see:
    https://jestjs.io/docs/code-transformation

    Details:

    SyntaxError: /Users/Udhav1712/term-project-2025-team-3/sk-vaccine-app/app/__tests__/index.test.tsx: Unexpected token (76:0)

      74 |     
      75 |     // make useNavigation return the mock object
    > 76 | =
         | ^
      77 |     //useNavigation.mockReturnValue(mockNavigation);
      78 |
      79 |

      at constructor (node_modules/@babel/parser/src/parse-error.ts:95:45)
      at TypeScriptParserMixin.toParseError [as raise] (node_modules/@babel/parser/src/tokenizer/index.ts:1497:19)
      at TypeScriptParserMixin.raise [as unexpected] (node_modules/@babel/parser/src/tokenizer/index.ts:1537:16)
      at TypeScriptParserMixin.unexpected (node_modules/@babel/parser/src/parser/expression.ts:1316:16)
      at TypeScriptParserMixin.parseExprAtom (node_modules/@babel/parser/src/plugins/jsx/index.ts:583:22)
      at TypeScriptParserMixin.parseExprAtom [as parseExprSubscripts] (node_modules/@babel/parser/src/parser/expression.ts:709:23)
      at TypeScriptParserMixin.parseExprSubscripts [as parseUpdate] (node_modules/@babel/parser/src/parser/expression.ts:688:21)
      at TypeScriptParserMixin.parseUpdate (node_modules/@babel/parser/src/parser/expression.ts:650:23)
      at TypeScriptParserMixin.parseMaybeUnary (node_modules/@babel/parser/src/plugins/typescript/index.ts:3655:20)
      at TypeScriptParserMixin.parseMaybeUnary [as parseMaybeUnaryOrPrivate] (node_modules/@babel/parser/src/parser/expression.ts:389:14)
      at TypeScriptParserMixin.parseMaybeUnaryOrPrivate [as parseExprOps] (node_modules/@babel/parser/src/parser/expression.ts:401:23)
      at TypeScriptParserMixin.parseExprOps [as parseMaybeConditional] (node_modules/@babel/parser/src/parser/expression.ts:356:23)
      at TypeScriptParserMixin.parseMaybeConditional (node_modules/@babel/parser/src/parser/expression.ts:298:21)
      at TypeScriptParserMixin.parseMaybeAssign (node_modules/@babel/parser/src/plugins/typescript/index.ts:3527:22)
      at TypeScriptParserMixin.parseMaybeAssign [as parseExpressionBase] (node_modules/@babel/parser/src/parser/expression.ts:221:23)
      at parseExpressionBase (node_modules/@babel/parser/src/parser/expression.ts:212:39)
      at TypeScriptParserMixin.callback [as allowInAnd] (node_modules/@babel/parser/src/parser/expression.ts:3110:16)
      at TypeScriptParserMixin.allowInAnd [as parseExpression] (node_modules/@babel/parser/src/parser/expression.ts:212:17)
      at TypeScriptParserMixin.parseExpression (node_modules/@babel/parser/src/parser/statement.ts:659:23)
      at TypeScriptParserMixin.parseStatementContent (node_modules/@babel/parser/src/plugins/typescript/index.ts:2976:20)
      at TypeScriptParserMixin.parseStatementContent [as parseStatementLike] (node_modules/@babel/parser/src/parser/statement.ts:437:17)
      at TypeScriptParserMixin.parseStatementLike [as parseStatementListItem] (node_modules/@babel/parser/src/parser/statement.ts:386:17)
      at TypeScriptParserMixin.parseStatementListItem [as parseBlockOrModuleBlockBody] (node_modules/@babel/parser/src/parser/statement.ts:1420:16)
      at TypeScriptParserMixin.parseBlockOrModuleBlockBody [as parseBlockBody] (node_modules/@babel/parser/src/parser/statement.ts:1393:10)
      at TypeScriptParserMixin.parseBlockBody [as parseBlock] (node_modules/@babel/parser/src/parser/statement.ts:1361:10)
      at TypeScriptParserMixin.parseBlock [as parseFunctionBody] (node_modules/@babel/parser/src/parser/expression.ts:2560:24)
      at TypeScriptParserMixin.parseFunctionBody [as parseArrowExpression] (node_modules/@babel/parser/src/parser/expression.ts:2501:10)
      at TypeScriptParserMixin.parseArrowExpression [as parseParenAndDistinguishExpression] (node_modules/@babel/parser/src/parser/expression.ts:1797:12)
      at TypeScriptParserMixin.parseParenAndDistinguishExpression (node_modules/@babel/parser/src/parser/expression.ts:1126:21)
      at TypeScriptParserMixin.parseExprAtom (node_modules/@babel/parser/src/plugins/jsx/index.ts:583:22)
      at TypeScriptParserMixin.parseExprAtom [as parseExprSubscripts] (node_modules/@babel/parser/src/parser/expression.ts:709:23)
      at TypeScriptParserMixin.parseExprSubscripts [as parseUpdate] (node_modules/@babel/parser/src/parser/expression.ts:688:21)
      at TypeScriptParserMixin.parseUpdate (node_modules/@babel/parser/src/parser/expression.ts:650:23)
      at TypeScriptParserMixin.parseMaybeUnary (node_modules/@babel/parser/src/plugins/typescript/index.ts:3655:20)
      at TypeScriptParserMixin.parseMaybeUnary [as parseMaybeUnaryOrPrivate] (node_modules/@babel/parser/src/parser/expression.ts:389:14)
      at TypeScriptParserMixin.parseMaybeUnaryOrPrivate [as parseExprOps] (node_modules/@babel/parser/src/parser/expression.ts:401:23)
      at TypeScriptParserMixin.parseExprOps [as parseMaybeConditional] (node_modules/@babel/parser/src/parser/expression.ts:356:23)
      at TypeScriptParserMixin.parseMaybeConditional (node_modules/@babel/parser/src/parser/expression.ts:298:21)
      at TypeScriptParserMixin.parseMaybeAssign (node_modules/@babel/parser/src/plugins/typescript/index.ts:3527:22)
      at parseMaybeAssign (node_modules/@babel/parser/src/parser/expression.ts:252:12)
      at TypeScriptParserMixin.callback [as allowInAnd] (node_modules/@babel/parser/src/parser/expression.ts:3115:12)
      at TypeScriptParserMixin.allowInAnd [as parseMaybeAssignAllowIn] (node_modules/@babel/parser/src/parser/expression.ts:251:17)
      at TypeScriptParserMixin.parseMaybeAssignAllowIn [as parseExprListItem] (node_modules/@babel/parser/src/parser/expression.ts:2723:18)
      at TypeScriptParserMixin.parseExprListItem [as parseCallExpressionArguments] (node_modules/@babel/parser/src/parser/expression.ts:1005:14)
      at TypeScriptParserMixin.parseCallExpressionArguments [as parseCoverCallAndAsyncArrowHead] (node_modules/@babel/parser/src/parser/expression.ts:883:29)
      at TypeScriptParserMixin.parseCoverCallAndAsyncArrowHead (node_modules/@babel/parser/src/parser/expression.ts:772:19)
      at TypeScriptParserMixin.parseSubscript (node_modules/@babel/parser/src/plugins/typescript/index.ts:2663:20)
      at TypeScriptParserMixin.parseSubscript [as parseSubscripts] (node_modules/@babel/parser/src/parser/expression.ts:730:19)
      at TypeScriptParserMixin.parseSubscripts [as parseExprSubscripts] (node_modules/@babel/parser/src/parser/expression.ts:715:17)
      at TypeScriptParserMixin.parseExprSubscripts [as parseUpdate] (node_modules/@babel/parser/src/parser/expression.ts:688:21)
      at TypeScriptParserMixin.parseUpdate (node_modules/@babel/parser/src/parser/expression.ts:650:23)
      at TypeScriptParserMixin.parseMaybeUnary (node_modules/@babel/parser/src/plugins/typescript/index.ts:3655:20)
      at TypeScriptParserMixin.parseMaybeUnary [as parseMaybeUnaryOrPrivate] (node_modules/@babel/parser/src/parser/expression.ts:389:14)
      at TypeScriptParserMixin.parseMaybeUnaryOrPrivate [as parseExprOps] (node_modules/@babel/parser/src/parser/expression.ts:401:23)
      at TypeScriptParserMixin.parseExprOps [as parseMaybeConditional] (node_modules/@babel/parser/src/parser/expression.ts:356:23)
      at TypeScriptParserMixin.parseMaybeConditional (node_modules/@babel/parser/src/parser/expression.ts:298:21)
      at TypeScriptParserMixin.parseMaybeAssign (node_modules/@babel/parser/src/plugins/typescript/index.ts:3527:22)
      at TypeScriptParserMixin.parseMaybeAssign [as parseExpressionBase] (node_modules/@babel/parser/src/parser/expression.ts:221:23)
      at parseExpressionBase (node_modules/@babel/parser/src/parser/expression.ts:212:39)
      at TypeScriptParserMixin.callback [as allowInAnd] (node_modules/@babel/parser/src/parser/expression.ts:3110:16)
      at TypeScriptParserMixin.allowInAnd [as parseExpression] (node_modules/@babel/parser/src/parser/expression.ts:212:17)
      at TypeScriptParserMixin.parseExpression (node_modules/@babel/parser/src/parser/statement.ts:659:23)
      at TypeScriptParserMixin.parseStatementContent (node_modules/@babel/parser/src/plugins/typescript/index.ts:2976:20)
      at TypeScriptParserMixin.parseStatementContent [as parseStatementLike] (node_modules/@babel/parser/src/parser/statement.ts:437:17)
      at TypeScriptParserMixin.parseStatementLike [as parseModuleItem] (node_modules/@babel/parser/src/parser/statement.ts:374:17)
      at TypeScriptParserMixin.parseModuleItem [as parseBlockOrModuleBlockBody] (node_modules/@babel/parser/src/parser/statement.ts:1419:16)
      at TypeScriptParserMixin.parseBlockOrModuleBlockBody [as parseBlockBody] (node_modules/@babel/parser/src/parser/statement.ts:1393:10)
      at TypeScriptParserMixin.parseBlockBody [as parseProgram] (node_modules/@babel/parser/src/parser/statement.ts:225:10)
      at TypeScriptParserMixin.parseProgram [as parseTopLevel] (node_modules/@babel/parser/src/parser/statement.ts:203:25)
      at TypeScriptParserMixin.parseTopLevel (node_modules/@babel/parser/src/parser/index.ts:90:10)
      at TypeScriptParserMixin.parse (node_modules/@babel/parser/src/plugins/typescript/index.ts:4112:20)
      at parse (node_modules/@babel/parser/src/index.ts:66:38)
      at parser (node_modules/@babel/core/src/parser/index.ts:28:19)
          at parser.next (<anonymous>)
      at normalizeFile (node_modules/@babel/core/src/transformation/normalize-file.ts:50:24)
          at normalizeFile.next (<anonymous>)
      at run (node_modules/@babel/core/src/transformation/index.ts:40:36)
          at run.next (<anonymous>)
      at transform (node_modules/@babel/core/src/transform.ts:29:20)
          at transform.next (<anonymous>)
      at evaluateSync (node_modules/gensync/index.js:251:28)
      at sync (node_modules/gensync/index.js:89:14)
      at fn (node_modules/@babel/core/src/errors/rewrite-stack-trace.ts:99:14)
      at transformSync (node_modules/@babel/core/src/transform.ts:66:52)
      at ScriptTransformer.transformSource (node_modules/@jest/transform/build/ScriptTransformer.js:545:31)
      at ScriptTransformer._transformAndBuildScript (node_modules/@jest/transform/build/ScriptTransformer.js:674:40)
      at ScriptTransformer.transform (node_modules/@jest/transform/build/ScriptTransformer.js:726:19)
      at asyncGeneratorStep (node_modules/@babel/runtime/helpers/asyncToGenerator.js:3:17)
      at asyncGeneratorStep (node_modules/@babel/runtime/helpers/asyncToGenerator.js:17:9)

 PASS  interfaces/__tests__/iVaccineData.test.ts
 FAIL  services/__tests__/vaccineDataServiceAddition.test.ts
  ● Unit tests for VaccineDataService.getVaccineListVersionRemote › should get remote vaccine list version

    TypeError: _vaccineDataService.default is not a constructor

      46 |         } as any);
      47 |
    > 48 |         const version = await (new VaccineDataService()).getVaccineListVersionRemote();
         |                                ^
      49 |         
      50 |         expect(version).toEqual(mockResponse.version);
      51 |         expect(global.fetch).toHaveBeenCalled();

      at Object.<anonymous> (services/__tests__/vaccineDataServiceAddition.test.ts:48:32)
      at asyncGeneratorStep (node_modules/@babel/runtime/helpers/asyncToGenerator.js:3:17)
      at asyncGeneratorStep (node_modules/@babel/runtime/helpers/asyncToGenerator.js:17:9)
      at _next (node_modules/@babel/runtime/helpers/asyncToGenerator.js:22:7)
      at Object.<anonymous> (node_modules/@babel/runtime/helpers/asyncToGenerator.js:14:12)

  ● Unit tests for VaccineDataService.getVaccineListRemote › should get remote vaccine list

    TypeError: _vaccineDataService.default is not a constructor

      61 |         } as any);
      62 |
    > 63 |         const vaccineList = await (new VaccineDataService()).getVaccineListRemote();
         |                                    ^
      64 |         
      65 |         expect(vaccineList).toEqual(tempJson);
      66 |         expect(global.fetch).toHaveBeenCalled();

      at Object.<anonymous> (services/__tests__/vaccineDataServiceAddition.test.ts:63:36)
      at asyncGeneratorStep (node_modules/@babel/runtime/helpers/asyncToGenerator.js:3:17)
      at asyncGeneratorStep (node_modules/@babel/runtime/helpers/asyncToGenerator.js:17:9)
      at _next (node_modules/@babel/runtime/helpers/asyncToGenerator.js:22:7)
      at Object.<anonymous> (node_modules/@babel/runtime/helpers/asyncToGenerator.js:14:12)

  ● Unit tests for VaccineDataService.storeVaccineListLocal › should store vaccine list locally

    TypeError: _vaccineDataService.default is not a constructor

      84 |         VaccineEntity.query = jest.fn().mockResolvedValue(undefined);
      85 |
    > 86 |         await (new VaccineDataService()).storeVaccineListLocal(mockVaccineList as any);
         |                ^
      87 |         
      88 |         expect(VaccineEntity.query).toHaveBeenCalled();
      89 |     });

      at Object.<anonymous> (services/__tests__/vaccineDataServiceAddition.test.ts:86:16)
      at asyncGeneratorStep (node_modules/@babel/runtime/helpers/asyncToGenerator.js:3:17)
      at asyncGeneratorStep (node_modules/@babel/runtime/helpers/asyncToGenerator.js:17:9)
      at _next (node_modules/@babel/runtime/helpers/asyncToGenerator.js:22:7)
      at Object.<anonymous> (node_modules/@babel/runtime/helpers/asyncToGenerator.js:14:12)

  ● Unit tests for VaccineDataService.compareExternalPDFs › should compare external PDFs

    TypeError: Cannot read properties of undefined (reading 'prototype')

       99 |             ]
      100 |         };
    > 101 |         jest.spyOn(VaccineDataService.prototype as any, "getProductIDs").mockResolvedValue(mockProductIDs);
          |                                       ^
      102 |         jest.spyOn(global, 'fetch').mockResolvedValue({
      103 |             json: jest.fn().mockResolvedValue(mockProductJSON)
      104 |         } as any);

      at Object.prototype (services/__tests__/vaccineDataServiceAddition.test.ts:101:39)
      at asyncGeneratorStep (node_modules/@babel/runtime/helpers/asyncToGenerator.js:3:17)
      at asyncGeneratorStep (node_modules/@babel/runtime/helpers/asyncToGenerator.js:17:9)
      at _next (node_modules/@babel/runtime/helpers/asyncToGenerator.js:22:7)
      at Object.<anonymous> (node_modules/@babel/runtime/helpers/asyncToGenerator.js:14:12)

  ● Unit tests for VaccineDataService.getLocalPDFFilenames › should get local PDF filenames

    TypeError: _vaccineDataService.default is not a constructor

      129 |         VaccineEntity.query = jest.fn().mockResolvedValue(mockFilenames);
      130 |
    > 131 |         const result = await (new VaccineDataService()).getLocalPDFFilenames(123);
          |                               ^
      132 |         
      133 |         expect(result).toEqual(mockFilenames);
      134 |         expect(VaccineEntity.query).toHaveBeenCalled();

      at Object.<anonymous> (services/__tests__/vaccineDataServiceAddition.test.ts:131:31)
      at asyncGeneratorStep (node_modules/@babel/runtime/helpers/asyncToGenerator.js:3:17)
      at asyncGeneratorStep (node_modules/@babel/runtime/helpers/asyncToGenerator.js:17:9)
      at _next (node_modules/@babel/runtime/helpers/asyncToGenerator.js:22:7)
      at Object.<anonymous> (node_modules/@babel/runtime/helpers/asyncToGenerator.js:14:12)

  ● Unit tests for VaccineDataService.updateLocalPDFFilenames › should update local PDF filenames

    TypeError: _vaccineDataService.default is not a constructor

      140 |         VaccineEntity.query = jest.fn().mockResolvedValue(undefined);
      141 |
    > 142 |         await (new VaccineDataService()).updateLocalPDFFilenames(123, 'file1.pdf', 'file2.pdf');
          |                ^
      143 |         
      144 |         expect(VaccineEntity.query).toHaveBeenCalled();
      145 |     }, 10000); // Increased timeout for long-running test

      at Object.<anonymous> (services/__tests__/vaccineDataServiceAddition.test.ts:142:16)
      at asyncGeneratorStep (node_modules/@babel/runtime/helpers/asyncToGenerator.js:3:17)
      at asyncGeneratorStep (node_modules/@babel/runtime/helpers/asyncToGenerator.js:17:9)
      at _next (node_modules/@babel/runtime/helpers/asyncToGenerator.js:22:7)
      at Object.<anonymous> (node_modules/@babel/runtime/helpers/asyncToGenerator.js:14:12)

  ● Unit tests for VaccineDataService.getVaccineSheets › should fetch vaccine sheets in English

    TypeError: _vaccineDataService.default is not a constructor

      153 |         VaccineEntity.query = jest.fn().mockResolvedValue(mockVaccineSheets);
      154 |         
    > 155 |         const result = await (new VaccineDataService()).getVaccineSheets('english');
          |                               ^
      156 |         
      157 |         expect(result).toEqual(mockVaccineSheets);
      158 |         expect(VaccineEntity.query).toHaveBeenCalled();

      at Object.<anonymous> (services/__tests__/vaccineDataServiceAddition.test.ts:155:31)
      at asyncGeneratorStep (node_modules/@babel/runtime/helpers/asyncToGenerator.js:3:17)
      at asyncGeneratorStep (node_modules/@babel/runtime/helpers/asyncToGenerator.js:17:9)
      at _next (node_modules/@babel/runtime/helpers/asyncToGenerator.js:22:7)
      at Object.<anonymous> (node_modules/@babel/runtime/helpers/asyncToGenerator.js:14:12)

  ● Unit tests for VaccineDataService.storeVaccineListVersionLocal › should store vaccine list version locally

    TypeError: _vaccineDataService.default is not a constructor

      165 |         require('@react-native-async-storage/async-storage').setItem = mockSetItem;
      166 |
    > 167 |         await (new VaccineDataService()).storeVaccineListVersionLocal(1);
          |                ^
      168 |         
      169 |         expect(mockSetItem).toHaveBeenCalledWith("vaccine_list_version", "1");
      170 |     });

      at Object.<anonymous> (services/__tests__/vaccineDataServiceAddition.test.ts:167:16)
      at asyncGeneratorStep (node_modules/@babel/runtime/helpers/asyncToGenerator.js:3:17)
      at asyncGeneratorStep (node_modules/@babel/runtime/helpers/asyncToGenerator.js:17:9)
      at _next (node_modules/@babel/runtime/helpers/asyncToGenerator.js:22:7)
      at Object.<anonymous> (node_modules/@babel/runtime/helpers/asyncToGenerator.js:14:12)

  ● Unit tests for VaccineDataService.getVaccineListVersionLocal › should fetch vaccine list version locally

    TypeError: _vaccineDataService.default is not a constructor

      176 |         require('@react-native-async-storage/async-storage').getItem = mockGetItem;
      177 |
    > 178 |         const result = await (new VaccineDataService()).getVaccineListVersionLocal();
          |                               ^
      179 |         
      180 |         expect(result).toEqual(1);
      181 |         expect(mockGetItem).toHaveBeenCalled();

      at Object.<anonymous> (services/__tests__/vaccineDataServiceAddition.test.ts:178:31)
      at asyncGeneratorStep (node_modules/@babel/runtime/helpers/asyncToGenerator.js:3:17)
      at asyncGeneratorStep (node_modules/@babel/runtime/helpers/asyncToGenerator.js:17:9)
      at _next (node_modules/@babel/runtime/helpers/asyncToGenerator.js:22:7)
      at Object.<anonymous> (node_modules/@babel/runtime/helpers/asyncToGenerator.js:14:12)

  ● Unit tests for VaccineDataService.getVaccineListVersionLocal › should handle missing local vaccine list version

    TypeError: _vaccineDataService.default is not a constructor

      186 |         require('@react-native-async-storage/async-storage').getItem = mockGetItem;
      187 |
    > 188 |         const result = await (new VaccineDataService()).getVaccineListVersionLocal();
          |                               ^
      189 |         
      190 |         expect(result).toEqual(-1);
      191 |         expect(mockGetItem).toHaveBeenCalled();

      at Object.<anonymous> (services/__tests__/vaccineDataServiceAddition.test.ts:188:31)
      at asyncGeneratorStep (node_modules/@babel/runtime/helpers/asyncToGenerator.js:3:17)
      at asyncGeneratorStep (node_modules/@babel/runtime/helpers/asyncToGenerator.js:17:9)
      at _next (node_modules/@babel/runtime/helpers/asyncToGenerator.js:22:7)
      at Object.<anonymous> (node_modules/@babel/runtime/helpers/asyncToGenerator.js:14:12)

  ● Unit tests for VaccineDataService.downloadVaccinePDF › should download vaccine PDF

    TypeError: _vaccineDataService.default is not a constructor

      198 |         require('expo-file-system').downloadAsync = mockDownloadAsync;
      199 |         
    > 200 |         const result = await (new VaccineDataService()).downloadVaccinePDF(123, 456);
          |                               ^
      201 |         
      202 |         expect(result).toEqual('path/to/downloaded/pdf');
      203 |         expect(mockDownloadAsync).toHaveBeenCalled();

      at Object.<anonymous> (services/__tests__/vaccineDataServiceAddition.test.ts:200:31)
      at asyncGeneratorStep (node_modules/@babel/runtime/helpers/asyncToGenerator.js:3:17)
      at asyncGeneratorStep (node_modules/@babel/runtime/helpers/asyncToGenerator.js:17:9)
      at _next (node_modules/@babel/runtime/helpers/asyncToGenerator.js:22:7)
      at Object.<anonymous> (node_modules/@babel/runtime/helpers/asyncToGenerator.js:14:12)

  ● Unit tests for VaccineDataService.downloadVaccinePDF › should handle download vaccine PDF failure

    TypeError: _vaccineDataService.default is not a constructor

      208 |         require('expo-file-system').downloadAsync = mockDownloadAsync;
      209 |
    > 210 |         const result = await (new VaccineDataService()).downloadVaccinePDF(123, 456);
          |                               ^
      211 |         
      212 |         expect(result).toEqual('');
      213 |         expect(mockDownloadAsync).toHaveBeenCalled();

      at Object.<anonymous> (services/__tests__/vaccineDataServiceAddition.test.ts:210:31)
      at asyncGeneratorStep (node_modules/@babel/runtime/helpers/asyncToGenerator.js:3:17)
      at asyncGeneratorStep (node_modules/@babel/runtime/helpers/asyncToGenerator.js:17:9)
      at _next (node_modules/@babel/runtime/helpers/asyncToGenerator.js:22:7)
      at Object.<anonymous> (node_modules/@babel/runtime/helpers/asyncToGenerator.js:14:12)


  ●  Cannot log after tests are done. Did you forget to wait for something async in your test?
    Attempted to log "2025-02-25 19:09:11 INFO : Entity initialization starting, should run after db initialization unless this is a test ".

      at console.log (node_modules/@jest/console/build/BufferedConsole.js:156:10)
      at logs.consoleTransport [as _transport] (node_modules/react-native-logs/dist/transports/consoleTransport.js:49:13)
      at logs._sendToTransport (node_modules/react-native-logs/dist/index.js:155:16)
      at node_modules/react-native-logs/dist/index.js:118:16
      at Timeout._onTimeout (node_modules/react-native-logs/dist/index.js:47:12)


  ●  Cannot log after tests are done. Did you forget to wait for something async in your test?
    Attempted to log "2025-02-25 19:09:11 INFO : Entity is initalized with mock database ".

      at console.log (node_modules/@jest/console/build/BufferedConsole.js:156:10)
      at logs.consoleTransport [as _transport] (node_modules/react-native-logs/dist/transports/consoleTransport.js:49:13)
      at logs._sendToTransport (node_modules/react-native-logs/dist/index.js:155:16)
      at node_modules/react-native-logs/dist/index.js:118:16
      at Timeout._onTimeout (node_modules/react-native-logs/dist/index.js:47:12)


  ●  Cannot log after tests are done. Did you forget to wait for something async in your test?
    Attempted to log "2025-02-25 19:09:11 INFO : creating table for entity TestClass: ".

      at console.log (node_modules/@jest/console/build/BufferedConsole.js:156:10)
      at logs.consoleTransport [as _transport] (node_modules/react-native-logs/dist/transports/consoleTransport.js:49:13)
      at logs._sendToTransport (node_modules/react-native-logs/dist/index.js:155:16)
      at node_modules/react-native-logs/dist/index.js:118:16
      at Timeout._onTimeout (node_modules/react-native-logs/dist/index.js:47:12)


  ●  Cannot log after tests are done. Did you forget to wait for something async in your test?
    Attempted to log "2025-02-25 19:09:11 INFO : Entity initialization starting, should run after db initialization unless this is a test ".

      at console.log (node_modules/@jest/console/build/BufferedConsole.js:156:10)
      at logs.consoleTransport [as _transport] (node_modules/react-native-logs/dist/transports/consoleTransport.js:49:13)
      at logs._sendToTransport (node_modules/react-native-logs/dist/index.js:155:16)
      at node_modules/react-native-logs/dist/index.js:118:16
      at Timeout._onTimeout (node_modules/react-native-logs/dist/index.js:47:12)


  ●  Cannot log after tests are done. Did you forget to wait for something async in your test?
    Attempted to log "2025-02-25 19:09:11 INFO : Entity is initalized with mock database ".

      at console.log (node_modules/@jest/console/build/BufferedConsole.js:156:10)
      at logs.consoleTransport [as _transport] (node_modules/react-native-logs/dist/transports/consoleTransport.js:49:13)
      at logs._sendToTransport (node_modules/react-native-logs/dist/index.js:155:16)
      at node_modules/react-native-logs/dist/index.js:118:16
      at Timeout._onTimeout (node_modules/react-native-logs/dist/index.js:47:12)


  ●  Cannot log after tests are done. Did you forget to wait for something async in your test?
    Attempted to log "2025-02-25 19:09:11 INFO : creating table for entity TestClass: ".

      at console.log (node_modules/@jest/console/build/BufferedConsole.js:156:10)
      at logs.consoleTransport [as _transport] (node_modules/react-native-logs/dist/transports/consoleTransport.js:49:13)
      at logs._sendToTransport (node_modules/react-native-logs/dist/index.js:155:16)
      at node_modules/react-native-logs/dist/index.js:118:16
      at Timeout._onTimeout (node_modules/react-native-logs/dist/index.js:47:12)


  ●  Cannot log after tests are done. Did you forget to wait for something async in your test?
    Attempted to log "2025-02-25 19:09:11 INFO : Entity initialization starting, should run after db initialization unless this is a test ".

      at console.log (node_modules/@jest/console/build/BufferedConsole.js:156:10)
      at logs.consoleTransport [as _transport] (node_modules/react-native-logs/dist/transports/consoleTransport.js:49:13)
      at logs._sendToTransport (node_modules/react-native-logs/dist/index.js:155:16)
      at node_modules/react-native-logs/dist/index.js:118:16
      at Timeout._onTimeout (node_modules/react-native-logs/dist/index.js:47:12)


  ●  Cannot log after tests are done. Did you forget to wait for something async in your test?
    Attempted to log "2025-02-25 19:09:11 INFO : Entity is initalized with mock database ".

      at console.log (node_modules/@jest/console/build/BufferedConsole.js:156:10)
      at logs.consoleTransport [as _transport] (node_modules/react-native-logs/dist/transports/consoleTransport.js:49:13)
      at logs._sendToTransport (node_modules/react-native-logs/dist/index.js:155:16)
      at node_modules/react-native-logs/dist/index.js:118:16
      at Timeout._onTimeout (node_modules/react-native-logs/dist/index.js:47:12)


  ●  Cannot log after tests are done. Did you forget to wait for something async in your test?
    Attempted to log "2025-02-25 19:09:11 INFO : Entity initialization starting, should run after db initialization unless this is a test ".

      at console.log (node_modules/@jest/console/build/BufferedConsole.js:156:10)
      at logs.consoleTransport [as _transport] (node_modules/react-native-logs/dist/transports/consoleTransport.js:49:13)
      at logs._sendToTransport (node_modules/react-native-logs/dist/index.js:155:16)
      at node_modules/react-native-logs/dist/index.js:118:16
      at Timeout._onTimeout (node_modules/react-native-logs/dist/index.js:47:12)


  ●  Cannot log after tests are done. Did you forget to wait for something async in your test?
    Attempted to log "2025-02-25 19:09:11 INFO : Entity is initalized with mock database ".

      at console.log (node_modules/@jest/console/build/BufferedConsole.js:156:10)
      at logs.consoleTransport [as _transport] (node_modules/react-native-logs/dist/transports/consoleTransport.js:49:13)
      at logs._sendToTransport (node_modules/react-native-logs/dist/index.js:155:16)
      at node_modules/react-native-logs/dist/index.js:118:16
      at Timeout._onTimeout (node_modules/react-native-logs/dist/index.js:47:12)


  ●  Cannot log after tests are done. Did you forget to wait for something async in your test?
    Attempted to log "2025-02-25 19:09:11 INFO : Entity initialization starting, should run after db initialization unless this is a test ".

      at console.log (node_modules/@jest/console/build/BufferedConsole.js:156:10)
      at logs.consoleTransport [as _transport] (node_modules/react-native-logs/dist/transports/consoleTransport.js:49:13)
      at logs._sendToTransport (node_modules/react-native-logs/dist/index.js:155:16)
      at node_modules/react-native-logs/dist/index.js:118:16
      at Timeout._onTimeout (node_modules/react-native-logs/dist/index.js:47:12)


  ●  Cannot log after tests are done. Did you forget to wait for something async in your test?
    Attempted to log "2025-02-25 19:09:11 INFO : Entity is initalized with mock database ".

      at console.log (node_modules/@jest/console/build/BufferedConsole.js:156:10)
      at logs.consoleTransport [as _transport] (node_modules/react-native-logs/dist/transports/consoleTransport.js:49:13)
      at logs._sendToTransport (node_modules/react-native-logs/dist/index.js:155:16)
      at node_modules/react-native-logs/dist/index.js:118:16
      at Timeout._onTimeout (node_modules/react-native-logs/dist/index.js:47:12)


  ●  Cannot log after tests are done. Did you forget to wait for something async in your test?
    Attempted to log "2025-02-25 19:09:11 INFO : Entity initialization starting, should run after db initialization unless this is a test ".

      at console.log (node_modules/@jest/console/build/BufferedConsole.js:156:10)
      at logs.consoleTransport [as _transport] (node_modules/react-native-logs/dist/transports/consoleTransport.js:49:13)
      at logs._sendToTransport (node_modules/react-native-logs/dist/index.js:155:16)
      at node_modules/react-native-logs/dist/index.js:118:16
      at Timeout._onTimeout (node_modules/react-native-logs/dist/index.js:47:12)


  ●  Cannot log after tests are done. Did you forget to wait for something async in your test?
    Attempted to log "2025-02-25 19:09:11 INFO : Entity is initalized with mock database ".

      at console.log (node_modules/@jest/console/build/BufferedConsole.js:156:10)
      at logs.consoleTransport [as _transport] (node_modules/react-native-logs/dist/transports/consoleTransport.js:49:13)
      at logs._sendToTransport (node_modules/react-native-logs/dist/index.js:155:16)
      at node_modules/react-native-logs/dist/index.js:118:16
      at Timeout._onTimeout (node_modules/react-native-logs/dist/index.js:47:12)

 FAIL  myorm/__tests__/decorators.test.ts
  ● Unit tests for myorm decorators › Test @Entity › Test with one primary column

    expect(jest.fn()).toHaveBeenCalledWith(...expected)

    Expected: "CREATE TABLE IF NOT EXISTS testclass (
      id INTEGER PRIMARY KEY AUTOINCREMENT
    );"

    Number of calls: 0

      56 |             entity(TestClass as any);
      57 |
    > 58 |             expect(mockdb.execSync).toHaveBeenCalledWith(
         |                                     ^
      59 |                 'CREATE TABLE IF NOT EXISTS testclass (\n  id INTEGER PRIMARY KEY AUTOINCREMENT\n);'
      60 |             )
      61 |

      at Object.toHaveBeenCalledWith (myorm/__tests__/decorators.test.ts:58:37)

  ● Unit tests for myorm decorators › Test @Entity › Test with primary column and other columns

    expect(jest.fn()).toHaveBeenCalledWith(...expected)

    Expected: "CREATE TABLE IF NOT EXISTS testclass (
      id INTEGER PRIMARY KEY AUTOINCREMENT,
      columnone TEXT NULL,
      columntwo TEXT NOT NULL
    );"

    Number of calls: 0

      104 |             entity(TestClass as any);
      105 |
    > 106 |             expect(mockdb.execSync).toHaveBeenCalledWith(
          |                                     ^
      107 |                 "CREATE TABLE IF NOT EXISTS testclass (\n  id INTEGER PRIMARY KEY AUTOINCREMENT,\n  columnone TEXT NULL,\n  columntwo TEXT NOT NULL\n);"
      108 |             );
      109 |

      at Object.toHaveBeenCalledWith (myorm/__tests__/decorators.test.ts:106:37)

  ● Unit tests for myorm decorators › Test @Entity › Test immutable entity with different fields (should drop table)

    TypeError: Cannot read properties of undefined (reading 'map')

      221 |             const result = db.getAllSync(`PRAGMA table_info('${prototype._tableName}');`);
      222 |             const tableColumns = result
    > 223 |                 .map(
          |                  ^
      224 |                     (col: any) => {
      225 |                         return { name: col.name, type: col.type}
      226 |                     })

      at map (myorm/decorators.ts:223:18)
      at Object.entity (myorm/__tests__/decorators.test.ts:173:13)

  ● Unit tests for myorm decorators › Test @Entity › Test immutable entity with matching fields (should not drop table)

    TypeError: Cannot read properties of undefined (reading 'map')

      221 |             const result = db.getAllSync(`PRAGMA table_info('${prototype._tableName}');`);
      222 |             const tableColumns = result
    > 223 |                 .map(
          |                  ^
      224 |                     (col: any) => {
      225 |                         return { name: col.name, type: col.type}
      226 |                     })

      at map (myorm/decorators.ts:223:18)
      at Object.entity (myorm/__tests__/decorators.test.ts:204:4)

 PASS  hooks/__tests__/locationData.test.ts
 PASS  services/__tests__/clinicDataService.test.ts
 PASS  hooks/__tests__/clinicData.test.ts
  ● Console

    console.log
      2025-02-25 19:09:13 INFO : Entity initialization starting, should run after db initialization unless this is a test 

      at logs.log [as _transport] (node_modules/react-native-logs/dist/transports/consoleTransport.js:50:17)

    console.log
      2025-02-25 19:09:13 INFO : Entity is initalized with mock database 

      at logs.log [as _transport] (node_modules/react-native-logs/dist/transports/consoleTransport.js:50:17)

    console.log
      2025-02-25 19:09:13 INFO : creating table for entity ClinicEntity: 

      at logs.log [as _transport] (node_modules/react-native-logs/dist/transports/consoleTransport.js:50:17)

 PASS  services/__tests__/locationDataService.test.ts
 PASS  myorm/__tests__/base-entity.test.ts
 FAIL  tests/vaccine-info.test.tsx (7.324 s)
  ● VaccineInfo vaccine_list › Should filter out vaccines based on search input

    Found multiple elements with text: FluShield Plus

       8 |         const search_input = getByPlaceholderText( 'Search...');
       9 |         fireEvent.changeText(search_input, 'FluShield');
    > 10 |         expect(getByText('FluShield Plus')).toBeTruthy();
         |                ^
      11 |         });
      12 |
      13 |     it('Should display the newly added vaccine to list', () =>{

      at Object.getByText (tests/vaccine-info.test.tsx:10:16)

  ● VaccineInfo vaccine_list › Should display the newly added vaccine to list

    Unable to find an element with text: A_vaccine

    <View>
      <View>
        <TextInput
          placeholder="Search..."
          value="A_vaccine"
        />
      </View>
      <View>
        <RCTScrollView>
          <View />
        </RCTScrollView>
      </View>
    </View>

      23 |         fireEvent.changeText(search_input, 'A_vaccine');
      24 |         rerender(<VaccineInfo initialVaccines = {[...initialVaccines, new_vaccine]} />);
    > 25 |         expect(getByText(new_vaccine)).toBeTruthy();
         |                ^
      26 |         });
      27 |
      28 |     it('Should remove vaccine from the list and not display it', () => {

      at Object.getByText (tests/vaccine-info.test.tsx:25:16)

Test Suites: 5 failed, 1 skipped, 6 passed, 11 of 12 total
Tests:       19 failed, 2 skipped, 93 passed, 114 total
Snapshots:   0 total
Time:        11.56 s
Ran all test suites.


