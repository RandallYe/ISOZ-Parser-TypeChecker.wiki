This page provides an instructions of how to use this parser.

Table of Contents:
1. [General Usage](#usage)
- [ParseISOZ](#parseisoz)
    + [Command Line Help](#cmdlinehelp)
    + [Parse specificaitons in Latex or Unicode](#latex_or_unicode)
    + [Parse specificaitons in Latex and output its unicode representation](#latex_o_unicode)
    + [Parse specificaitons in Latex and output tokens after lexing](#latex_o_token)
    + [Parse specificaitons in Latex and output concrete syntax](#latex_o_syntax)
    + [Parse specificaitons in Latex and output stage 1](#latex_o_syn_1)
    + [Parse specificaitons in Latex and output stage 2](#latex_o_syn_2)
    + [Parse specificaitons in Latex and output stage 3](#latex_o_syn_3)
    + [Parse specificaitons in Latex and output stage 4](#latex_o_syn_4)


2. [[Parsing Examples|Usage-Examples]]

### <a name="usage"></a>General Usage
#### <a name="parseisoz"></a>ParseISOZ
**ParseISOZ** is a command line UI to parse ISOZ specifications in Latex or Unicode, and output intemediate results 
- Unicode representation of Latex specifications, [-**o** option]
- Tokens, [-**s** 1]
- Concrete syntax by Happy (initial syntax and ExprPredicate for both Expressions and Predicates), [-**s** 0x02]
- Stage 1: concrete syntax after transformation of ExprPredicate to Expressions and Predicates, [-**s** 0x04]
- Stage 2: concrete syntax after transformation of Expressions according to user defined operators with precedence and associativity, [-**s** 0x08]
- Stage 3: concrete syntax after syntactic transformation rules in Clause 12, [-**s** 0x10]
- Stage 4: annotated syntax after type inference rules in Clause 13. [-**s** 0x20]

##### <a name="cmdlinehelp"></a>Command line help
```
Usage: ParseISOZ [OPTIONS...] [file [...]]
  -h, -?         --help                       show help
  -l             --show                       Show options
  -o OutputFile  --output-unicode=OutputFile  Output internal representation of specification in Unicode to the file
  -s Stage       --stage=Stage                Stages to print:
                                                  6 bit-wise (0b111111)
                                                      1st bit: Tokens
                                                      2nd bit: Concrete syntax
                                                      3rd bit: Syntax Transformation (Stage 1)
                                                      4th bit: Syntax Transformation (Stage 2: Expression)
                                                      5th bit: Syntax Transformation (Stage 3: )
                                                      6th bit: Syntax Transformation (Stage 4: Type checked)
  -u             --unicode                    Input file is Unicode (instead of default LaTeX markup)
  -v             --verbose                    verbose output
  -V             --version                    show version number
```

##### <a name="latex_or_unicode"></a>Parse specificaitons in Latex or Unicode
- Latex
```
$ ParseISOZ res/specs/ISOZ/toolkits/prelude.tex
```
- Unicode
```
$ ParseISOZ -u res/specs/ISOZ/toolkits/prelude.utf8
```
##### <a name="latex_o_unicode"></a>Parse specificaitons in Latex and output its unicode representation
```
$ ParseISOZ res/specs/ISOZ/toolkits/prelude.tex -o prelude.utf8
```
- content of prelude.utf8
```
─section prelude 
─ generic (ℙ _) 
─[𝔸] 
╷ℕ : ℙ 𝔸 
╷number_literal_0 : ℕ number_literal_1 : ℕ 
─ function 30 leftassoc (_ + _) 
╷_ + _ : ℙ ((𝔸 × 𝔸) × 𝔸) | ∀ m, n : ℕ ⦁ ∃↘1↖ p : (_ + _) ⦁ p.1 = (m, n) ∀ m, n : ℕ ⦁ m + n ∈ ℕ ∀ m, n : ℕ | m + 1 = n + 1 ⦁ m = n ∀ n : ℕ ⦁ ¬ n + 1 = 0 ∀ w : ℙ ℕ | 0 ∈ w ∧ (∀ y : w ⦁ y + 1 ∈ w) ⦁ w = ℕ ∀ m : ℕ ⦁ m + 0 = m ∀ m, n : ℕ ⦁ m + (n + 1) = (m + n) + 1 
```

##### <a name="latex_o_token"></a>Parse specificaitons in Latex and output tokens after lexing
```
$ ParseISOZ res/specs/ISOZ/toolkits/prelude.tex -s 0x1

PT (AlexPn 0 1 1) T_ZED_SEC (Just "\9472")
PT (AlexPn 1 1 2) (T_KEYWORD "section" 23) (Just "section")
PT (AlexPn 9 1 10) T_NAME (Just "prelude")
PT (AlexPn 16 1 17) T_END (Just "\8233")
PT (AlexPn 18 2 1) T_ZED (Just "\9472")
PT (AlexPn 20 2 3) (T_KEYWORD "generic" 15) (Just "generic")
PT (AlexPn 28 2 11) T_LPARENT (Just "(")
PT (AlexPn 29 2 12) T_PRE (Just "\8473")
PT (AlexPn 31 2 14) (T_KEYWORD "_" 11) (Just "_")
PT (AlexPn 32 2 15) T_RPARENT (Just ")")
PT (AlexPn 33 2 16) T_END (Just "\8233")
PT (AlexPn 35 3 1) T_ZED (Just "\9472")
PT (AlexPn 36 3 2) T_LBRACKET (Just "[")
PT (AlexPn 37 3 3) T_NAME (Just "\120120")
PT (AlexPn 38 3 4) T_RBRACKET (Just "]")
PT (AlexPn 39 3 5) T_END (Just "\8233")
PT (AlexPn 41 4 1) T_AX (Just "\9591")
PT (AlexPn 42 4 2) T_NAME (Just "\8469")
PT (AlexPn 44 4 4) (T_KEYWORD ":" 6) (Just ":")
PT (AlexPn 46 4 6) (T_KEYWORD "\8473" 32) (Just "\8473")
PT (AlexPn 48 4 8) T_NAME (Just "\120120")
PT (AlexPn 49 4 9) T_END (Just "\8233")
PT (AlexPn 51 5 1) T_AX (Just "\9591")
PT (AlexPn 52 5 2) T_NAME (Just "number_literal_0")
PT (AlexPn 69 5 19) (T_KEYWORD ":" 6) (Just ":")
PT (AlexPn 71 5 21) T_NAME (Just "\8469")
PT (AlexPn 72 5 22) T_NL (Just "\8232")
PT (AlexPn 73 5 23) T_NAME (Just "number_literal_1")
PT (AlexPn 90 5 40) (T_KEYWORD ":" 6) (Just ":")
PT (AlexPn 92 5 42) T_NAME (Just "\8469")
PT (AlexPn 93 5 43) T_END (Just "\8233")
PT (AlexPn 95 6 1) T_ZED (Just "\9472")
PT (AlexPn 97 6 3) (T_KEYWORD "function" 14) (Just "function")
PT (AlexPn 106 6 12) T_NUMERAL (Just "30")
PT (AlexPn 109 6 15) (T_KEYWORD "leftassoc" 17) (Just "leftassoc")
PT (AlexPn 119 6 25) T_LPARENT (Just "(")
PT (AlexPn 120 6 26) (T_KEYWORD "_" 11) (Just "_")
PT (AlexPn 122 6 28) T_I (Just "+")
PT (AlexPn 124 6 30) (T_KEYWORD "_" 11) (Just "_")
PT (AlexPn 125 6 31) T_RPARENT (Just ")")
PT (AlexPn 126 6 32) T_END (Just "\8233")
PT (AlexPn 128 7 1) T_AX (Just "\9591")
PT (AlexPn 129 7 2) (T_KEYWORD "_" 11) (Just "_")
PT (AlexPn 131 7 4) T_I (Just "+")
PT (AlexPn 133 7 6) (T_KEYWORD "_" 11) (Just "_")
PT (AlexPn 135 7 8) (T_KEYWORD ":" 6) (Just ":")
PT (AlexPn 137 7 10) (T_KEYWORD "\8473" 32) (Just "\8473")
PT (AlexPn 139 7 12) T_LPARENT (Just "(")
PT (AlexPn 140 7 13) T_LPARENT (Just "(")
PT (AlexPn 141 7 14) T_NAME (Just "\120120")
PT (AlexPn 143 7 16) (T_KEYWORD "\215" 28) (Just "\215")
PT (AlexPn 145 7 18) T_NAME (Just "\120120")
PT (AlexPn 146 7 19) T_RPARENT (Just ")")
PT (AlexPn 148 7 21) (T_KEYWORD "\215" 28) (Just "\215")
PT (AlexPn 150 7 23) T_NAME (Just "\120120")
PT (AlexPn 151 7 24) T_RPARENT (Just ")")
PT (AlexPn 153 7 26) (T_KEYWORD "|" 26) (Just "|")
PT (AlexPn 155 7 28) (T_KEYWORD "\8704" 35) (Just "\8704")
PT (AlexPn 155 7 28) T_START_SCHEMATEXT (Just "")
PT (AlexPn 157 7 30) T_NAME (Just "m")
PT (AlexPn 158 7 31) (T_KEYWORD "," 2) (Just ",")
PT (AlexPn 160 7 33) T_NAME (Just "n")
PT (AlexPn 162 7 35) (T_KEYWORD ":" 6) (Just ":")
PT (AlexPn 164 7 37) T_NAME (Just "\8469")
PT (AlexPn 166 7 39) (T_KEYWORD "\10625" 42) (Just "\10625")
PT (AlexPn 168 7 41) (T_KEYWORD "\8707\8600\&1\8598" 37) (Just "\8707\8600\&1\8598")
PT (AlexPn 173 7 46) T_NAME (Just "p")
PT (AlexPn 175 7 48) (T_KEYWORD ":" 6) (Just ":")
PT (AlexPn 177 7 50) T_LPARENT (Just "(")
PT (AlexPn 178 7 51) (T_KEYWORD "_" 11) (Just "_")
PT (AlexPn 180 7 53) T_I (Just "+")
PT (AlexPn 182 7 55) (T_KEYWORD "_" 11) (Just "_")
PT (AlexPn 183 7 56) T_RPARENT (Just ")")
PT (AlexPn 185 7 58) (T_KEYWORD "\10625" 42) (Just "\10625")
PT (AlexPn 187 7 60) T_NAME (Just "p")
PT (AlexPn 188 7 61) (T_KEYWORD "." 4) (Just ".")
PT (AlexPn 189 7 62) T_NUMERAL (Just "1")
PT (AlexPn 191 7 64) (T_KEYWORD "=" 9) (Just "=")
PT (AlexPn 193 7 66) T_LPARENT (Just "(")
PT (AlexPn 194 7 67) T_NAME (Just "m")
PT (AlexPn 195 7 68) (T_KEYWORD "," 2) (Just ",")
PT (AlexPn 197 7 70) T_NAME (Just "n")
PT (AlexPn 198 7 71) T_RPARENT (Just ")")
PT (AlexPn 199 7 72) T_NL (Just "\8232")
PT (AlexPn 200 7 73) (T_KEYWORD "\8704" 35) (Just "\8704")
PT (AlexPn 200 7 73) T_START_SCHEMATEXT (Just "")
PT (AlexPn 202 7 75) T_NAME (Just "m")
PT (AlexPn 203 7 76) (T_KEYWORD "," 2) (Just ",")
PT (AlexPn 205 7 78) T_NAME (Just "n")
PT (AlexPn 207 7 80) (T_KEYWORD ":" 6) (Just ":")
PT (AlexPn 209 7 82) T_NAME (Just "\8469")
PT (AlexPn 211 7 84) (T_KEYWORD "\10625" 42) (Just "\10625")
PT (AlexPn 213 7 86) T_NAME (Just "m")
PT (AlexPn 215 7 88) T_I (Just "+")
PT (AlexPn 217 7 90) T_NAME (Just "n")
PT (AlexPn 219 7 92) (T_KEYWORD "\8712" 38) (Just "\8712")
PT (AlexPn 221 7 94) T_NAME (Just "\8469")
PT (AlexPn 222 7 95) T_NL (Just "\8232")
PT (AlexPn 223 7 96) (T_KEYWORD "\8704" 35) (Just "\8704")
PT (AlexPn 223 7 96) T_START_SCHEMATEXT (Just "")
PT (AlexPn 225 7 98) T_NAME (Just "m")
PT (AlexPn 226 7 99) (T_KEYWORD "," 2) (Just ",")
PT (AlexPn 228 7 101) T_NAME (Just "n")
PT (AlexPn 230 7 103) (T_KEYWORD ":" 6) (Just ":")
PT (AlexPn 232 7 105) T_NAME (Just "\8469")
PT (AlexPn 234 7 107) (T_KEYWORD "|" 26) (Just "|")
PT (AlexPn 236 7 109) T_NAME (Just "m")
PT (AlexPn 238 7 111) T_I (Just "+")
PT (AlexPn 240 7 113) T_NUMERAL (Just "1")
PT (AlexPn 242 7 115) (T_KEYWORD "=" 9) (Just "=")
PT (AlexPn 244 7 117) T_NAME (Just "n")
PT (AlexPn 246 7 119) T_I (Just "+")
PT (AlexPn 248 7 121) T_NUMERAL (Just "1")
PT (AlexPn 250 7 123) (T_KEYWORD "\10625" 42) (Just "\10625")
PT (AlexPn 252 7 125) T_NAME (Just "m")
PT (AlexPn 254 7 127) (T_KEYWORD "=" 9) (Just "=")
PT (AlexPn 256 7 129) T_NAME (Just "n")
PT (AlexPn 257 7 130) T_NL (Just "\8232")
PT (AlexPn 258 7 131) (T_KEYWORD "\8704" 35) (Just "\8704")
PT (AlexPn 260 7 133) T_NAME (Just "n")
PT (AlexPn 262 7 135) (T_KEYWORD ":" 6) (Just ":")
PT (AlexPn 264 7 137) T_NAME (Just "\8469")
PT (AlexPn 266 7 139) (T_KEYWORD "\10625" 42) (Just "\10625")
PT (AlexPn 268 7 141) (T_KEYWORD "\172" 27) (Just "\172")
PT (AlexPn 270 7 143) T_NAME (Just "n")
PT (AlexPn 272 7 145) T_I (Just "+")
PT (AlexPn 274 7 147) T_NUMERAL (Just "1")
PT (AlexPn 276 7 149) (T_KEYWORD "=" 9) (Just "=")
PT (AlexPn 278 7 151) T_NUMERAL (Just "0")
PT (AlexPn 279 7 152) T_NL (Just "\8232")
PT (AlexPn 280 7 153) (T_KEYWORD "\8704" 35) (Just "\8704")
PT (AlexPn 282 7 155) T_NAME (Just "w")
PT (AlexPn 284 7 157) (T_KEYWORD ":" 6) (Just ":")
PT (AlexPn 286 7 159) (T_KEYWORD "\8473" 32) (Just "\8473")
PT (AlexPn 288 7 161) T_NAME (Just "\8469")
PT (AlexPn 290 7 163) (T_KEYWORD "|" 26) (Just "|")
PT (AlexPn 292 7 165) T_NUMERAL (Just "0")
PT (AlexPn 294 7 167) (T_KEYWORD "\8712" 38) (Just "\8712")
PT (AlexPn 296 7 169) T_NAME (Just "w")
PT (AlexPn 298 7 171) (T_KEYWORD "\8743" 39) (Just "\8743")
PT (AlexPn 300 7 173) T_LPARENT (Just "(")
PT (AlexPn 301 7 174) (T_KEYWORD "\8704" 35) (Just "\8704")
PT (AlexPn 303 7 176) T_NAME (Just "y")
PT (AlexPn 305 7 178) (T_KEYWORD ":" 6) (Just ":")
PT (AlexPn 307 7 180) T_NAME (Just "w")
PT (AlexPn 309 7 182) (T_KEYWORD "\10625" 42) (Just "\10625")
PT (AlexPn 311 7 184) T_NAME (Just "y")
PT (AlexPn 313 7 186) T_I (Just "+")
PT (AlexPn 315 7 188) T_NUMERAL (Just "1")
PT (AlexPn 317 7 190) (T_KEYWORD "\8712" 38) (Just "\8712")
PT (AlexPn 319 7 192) T_NAME (Just "w")
PT (AlexPn 320 7 193) T_RPARENT (Just ")")
PT (AlexPn 322 7 195) (T_KEYWORD "\10625" 42) (Just "\10625")
PT (AlexPn 324 7 197) T_NAME (Just "w")
PT (AlexPn 326 7 199) (T_KEYWORD "=" 9) (Just "=")
PT (AlexPn 328 7 201) T_NAME (Just "\8469")
PT (AlexPn 329 7 202) T_NL (Just "\8232")
PT (AlexPn 330 7 203) (T_KEYWORD "\8704" 35) (Just "\8704")
PT (AlexPn 332 7 205) T_NAME (Just "m")
PT (AlexPn 334 7 207) (T_KEYWORD ":" 6) (Just ":")
PT (AlexPn 336 7 209) T_NAME (Just "\8469")
PT (AlexPn 338 7 211) (T_KEYWORD "\10625" 42) (Just "\10625")
PT (AlexPn 340 7 213) T_NAME (Just "m")
PT (AlexPn 342 7 215) T_I (Just "+")
PT (AlexPn 344 7 217) T_NUMERAL (Just "0")
PT (AlexPn 346 7 219) (T_KEYWORD "=" 9) (Just "=")
PT (AlexPn 348 7 221) T_NAME (Just "m")
PT (AlexPn 349 7 222) T_NL (Just "\8232")
PT (AlexPn 350 7 223) (T_KEYWORD "\8704" 35) (Just "\8704")
PT (AlexPn 350 7 223) T_START_SCHEMATEXT (Just "")
PT (AlexPn 352 7 225) T_NAME (Just "m")
PT (AlexPn 353 7 226) (T_KEYWORD "," 2) (Just ",")
PT (AlexPn 355 7 228) T_NAME (Just "n")
PT (AlexPn 357 7 230) (T_KEYWORD ":" 6) (Just ":")
PT (AlexPn 359 7 232) T_NAME (Just "\8469")
PT (AlexPn 361 7 234) (T_KEYWORD "\10625" 42) (Just "\10625")
PT (AlexPn 363 7 236) T_NAME (Just "m")
PT (AlexPn 365 7 238) T_I (Just "+")
PT (AlexPn 367 7 240) T_LPARENT (Just "(")
PT (AlexPn 368 7 241) T_NAME (Just "n")
PT (AlexPn 370 7 243) T_I (Just "+")
PT (AlexPn 372 7 245) T_NUMERAL (Just "1")
PT (AlexPn 373 7 246) T_RPARENT (Just ")")
PT (AlexPn 375 7 248) (T_KEYWORD "=" 9) (Just "=")
PT (AlexPn 377 7 250) T_LPARENT (Just "(")
PT (AlexPn 378 7 251) T_NAME (Just "m")
PT (AlexPn 380 7 253) T_I (Just "+")
PT (AlexPn 382 7 255) T_NAME (Just "n")
PT (AlexPn 383 7 256) T_RPARENT (Just ")")
PT (AlexPn 385 7 258) T_I (Just "+")
PT (AlexPn 387 7 260) T_NUMERAL (Just "1")
PT (AlexPn 388 7 261) T_END (Just "\8233")
```

##### <a name="latex_o_syntax">Parse specificaitons in Latex and output concrete syntax
```
$ ParseISOZ res/specs/ISOZ/toolkits/prelude.tex -s 0x2
SpecSect
  [ SchNameMapAnn (fromList [])
  , OpMapAnn
      (fromList
         [ ( "+" , "function:30:leftassoc" )
         , ( "\215" , "generic:8:leftassoc" )
         , ( "\8473" , "generic::" )
         ])
  , PosAnn (Pn 0 1 1)
  ]
  [ Section
      [ PosAnn (Pn 0 1 1) ]
      "\9472"
      "prelude"
      (BaseSection2 [])
      "\8233"
      [ AxPara
          [ PosAnn (Pn 18 2 1) ]
          "\9472"
          [ OperatorPara2
              [ PosAnn (Pn 20 2 3) ]
              (GenericTemplate
                 [ PosAnn (Pn 20 2 3) ]
                 (PrefixCatTemplate
                    [ PosAnn (Pn 28 2 11) ]
                    (PrefixTemplate
                       [ PosAnn (Pn 28 2 11) ]
                       (PrePrefixName [ PosAnn (Pn 29 2 12) ] "\8473"))))
          ]
          "\8233"
      , AxPara
          [ PosAnn (Pn 35 3 1) ]
          "\9472"
          [ GivenPara2 [ PosAnn (Pn 36 3 2) ] [ "\120120" ] ]
          "\8233"
      , AxdefPara
          [ PosAnn (Pn 41 4 1) ]
          "\9591"
          (SchemaTextDecl
             [ PosAnn (Pn 42 4 2) ]
             (DeclPart
                [ PosAnn (Pn 42 4 2) ]
                [ Declaration
                    [ PosAnn (Pn 42 4 2) ]
                    [ DName [ PosAnn (Pn 42 4 2) ] "\8469" ]
                    (PowerExpr
                       [ PosAnn (Pn 46 4 6) ]
                       (RefExpr
                          [ PosAnn (Pn 48 4 8) ] (RName [ PosAnn (Pn 48 4 8) ] "\120120")))
                ]))
          "\8233"
      , AxdefPara
          [ PosAnn (Pn 51 5 1) ]
          "\9591"
          (SchemaTextDecl
             [ PosAnn (Pn 52 5 2) ]
             (DeclPart
                [ PosAnn (Pn 52 5 2) ]
                [ Declaration
                    [ PosAnn (Pn 52 5 2) ]
                    [ DName [ PosAnn (Pn 52 5 2) ] "number_literal_0" ]
                    (RefExpr
                       [ PosAnn (Pn 71 5 21) ] (RName [ PosAnn (Pn 71 5 21) ] "\8469"))
                , Declaration
                    [ PosAnn (Pn 73 5 23) ]
                    [ DName [ PosAnn (Pn 73 5 23) ] "number_literal_1" ]
                    (RefExpr
                       [ PosAnn (Pn 92 5 42) ] (RName [ PosAnn (Pn 92 5 42) ] "\8469"))
                ]))
          "\8233"
      , AxPara
          [ PosAnn (Pn 95 6 1) ]
          "\9472"
          [ OperatorPara2
              [ PosAnn (Pn 97 6 3) ]
              (FunctionTemplate
                 [ PosAnn (Pn 97 6 3) ]
                 (InfixCatTemplate
                    [ PosAnn (Pn 106 6 12) ]
                    (Prec [ PosAnn (Pn 106 6 12) ] "30")
                    (LeftAssoc [ PosAnn (Pn 109 6 15) ])
                    (InfixTemplate
                       [ PosAnn (Pn 119 6 25) ]
                       (InInfixName [ PosAnn (Pn 120 6 26) ] "+"))))
          ]
          "\8233"
      , AxdefPara
          [ PosAnn (Pn 128 7 1) ]
          "\9591"
          (SchemaText
             [ PosAnn (Pn 129 7 2) ]
             (DeclPart
                [ PosAnn (Pn 129 7 2) ]
                [ Declaration
                    [ PosAnn (Pn 129 7 2) ]
                    [ OpName
                        [ PosAnn (Pn 129 7 2) ]
                        (InfixOpName
                           [ PosAnn (Pn 129 7 2) ] (InInfixName [ PosAnn (Pn 129 7 2) ] "+"))
                    ]
                    (PowerExpr
                       [ PosAnn (Pn 137 7 10) ]
                       (ProdExpr
                          [ PosAnn (Pn 141 7 14) , ParserParDepthAnn 1 , ExprInParAnn ]
                          [ ProdExpr
                              [ PosAnn (Pn 141 7 14) , ParserParDepthAnn 0 , ExprInParAnn ]
                              [ RefExpr
                                  [ PosAnn (Pn 141 7 14) ]
                                  (RName [ PosAnn (Pn 141 7 14) ] "\120120")
                              , RefExpr
                                  [ PosAnn (Pn 145 7 18) ]
                                  (RName [ PosAnn (Pn 145 7 18) ] "\120120")
                              ]
                          , RefExpr
                              [ PosAnn (Pn 150 7 23) ] (RName [ PosAnn (Pn 150 7 23) ] "\120120")
                          ]))
                ])
             (AndPred
                [ PosAnn (Pn 155 7 28) ]
                (AndPred
                   [ PosAnn (Pn 155 7 28) ]
                   (AndPred
                      [ PosAnn (Pn 155 7 28) ]
                      (AndPred
                         [ PosAnn (Pn 155 7 28) ]
                         (AndPred
                            [ PosAnn (Pn 155 7 28) ]
                            (AndPred
                               [ PosAnn (Pn 155 7 28) ]
                               (ForallPred
                                  [ PosAnn (Pn 155 7 28) ]
                                  (SchemaTextDecl
                                     [ PosAnn (Pn 160 7 33) ]
                                     (DeclPart
                                        [ PosAnn (Pn 160 7 33) ]
                                        [ Declaration
                                            [ PosAnn (Pn 160 7 33) ]
                                            [ DName [ PosAnn (Pn 157 7 30) ] "m"
                                            , DName [ PosAnn (Pn 160 7 33) ] "n"
                                            ]
                                            (RefExpr
                                               [ PosAnn (Pn 164 7 37) ]
                                               (RName [ PosAnn (Pn 164 7 37) ] "\8469"))
                                        ]))
                                  (Exists1Pred
                                     [ PosAnn (Pn 168 7 41) ]
                                     (SchemaTextDecl
                                        [ PosAnn (Pn 173 7 46) ]
                                        (DeclPart
                                           [ PosAnn (Pn 173 7 46) ]
                                           [ Declaration
                                               [ PosAnn (Pn 173 7 46) ]
                                               [ DName [ PosAnn (Pn 173 7 46) ] "p" ]
                                               (RefExpr
                                                  [ PosAnn (Pn 177 7 50) ]
                                                  (OpRName
                                                     [ PosAnn (Pn 177 7 50) ]
                                                     (InfixOpName
                                                        [ PosAnn (Pn 178 7 51) ]
                                                        (InInfixName
                                                           [ PosAnn (Pn 178 7 51) ] "+"))))
                                           ]))
                                     (RelPred
                                        [ PosAnn (Pn 187 7 60) ]
                                        (InfixRel
                                           [ PosAnn (Pn 187 7 60) ]
                                           (InInfixRel
                                              [ PosAnn (Pn 187 7 60) ]
                                              (TupleSelExpr
                                                 [ PosAnn (Pn 187 7 60) ]
                                                 (RefExpr
                                                    [ PosAnn (Pn 187 7 60) ]
                                                    (RName [ PosAnn (Pn 187 7 60) ] "p"))
                                                 "1")
                                              [ IP_E
                                                  [ PosAnn (Pn 191 7 64) ]
                                                  "="
                                                  (TupleExtExpr
                                                     [ PosAnn (Pn 193 7 66) ]
                                                     (RefExpr
                                                        [ PosAnn (Pn 194 7 67) ]
                                                        (RName [ PosAnn (Pn 194 7 67) ] "m"))
                                                     [ RefExpr
                                                         [ PosAnn (Pn 197 7 70) ]
                                                         (RName [ PosAnn (Pn 197 7 70) ] "n")
                                                     ])
                                              ])))))
                               (ForallPred
                                  [ PosAnn (Pn 200 7 73) ]
                                  (SchemaTextDecl
                                     [ PosAnn (Pn 205 7 78) ]
                                     (DeclPart
                                        [ PosAnn (Pn 205 7 78) ]
                                        [ Declaration
                                            [ PosAnn (Pn 205 7 78) ]
                                            [ DName [ PosAnn (Pn 202 7 75) ] "m"
                                            , DName [ PosAnn (Pn 205 7 78) ] "n"
                                            ]
                                            (RefExpr
                                               [ PosAnn (Pn 209 7 82) ]
                                               (RName [ PosAnn (Pn 209 7 82) ] "\8469"))
                                        ]))
                                  (RelPred
                                     [ PosAnn (Pn 213 7 86) ]
                                     (InfixRel
                                        [ PosAnn (Pn 213 7 86) ]
                                        (InInfixRel
                                           [ PosAnn (Pn 213 7 86) ]
                                           (FuncApplExpr
                                              [ PosAnn (Pn 213 7 86) ]
                                              (InfixApp
                                                 [ PosAnn (Pn 213 7 86) ]
                                                 (InInfixApp
                                                    [ PosAnn (Pn 213 7 86) ]
                                                    (RefExpr
                                                       [ PosAnn (Pn 213 7 86) ]
                                                       (RName [ PosAnn (Pn 213 7 86) ] "m"))
                                                    "+"
                                                    (RefExpr
                                                       [ PosAnn (Pn 217 7 90) ]
                                                       (RName [ PosAnn (Pn 217 7 90) ] "n")))))
                                           [ IP_E
                                               [ PosAnn (Pn 219 7 92) ]
                                               "\8712"
                                               (RefExpr
                                                  [ PosAnn (Pn 221 7 94) ]
                                                  (RName [ PosAnn (Pn 221 7 94) ] "\8469"))
                                           ])))))
                            (ForallPred
                               [ PosAnn (Pn 223 7 96) ]
                               (SchemaText
                                  [ PosAnn (Pn 228 7 101) ]
                                  (DeclPart
                                     [ PosAnn (Pn 228 7 101) ]
                                     [ Declaration
                                         [ PosAnn (Pn 228 7 101) ]
                                         [ DName [ PosAnn (Pn 225 7 98) ] "m"
                                         , DName [ PosAnn (Pn 228 7 101) ] "n"
                                         ]
                                         (RefExpr
                                            [ PosAnn (Pn 232 7 105) ]
                                            (RName [ PosAnn (Pn 232 7 105) ] "\8469"))
                                     ])
                                  (RelPred
                                     [ PosAnn (Pn 236 7 109) ]
                                     (InfixRel
                                        [ PosAnn (Pn 236 7 109) ]
                                        (InInfixRel
                                           [ PosAnn (Pn 236 7 109) ]
                                           (FuncApplExpr
                                              [ PosAnn (Pn 236 7 109) ]
                                              (InfixApp
                                                 [ PosAnn (Pn 236 7 109) ]
                                                 (InInfixApp
                                                    [ PosAnn (Pn 236 7 109) ]
                                                    (RefExpr
                                                       [ PosAnn (Pn 236 7 109) ]
                                                       (RName [ PosAnn (Pn 236 7 109) ] "m"))
                                                    "+"
                                                    (NumExpr [ PosAnn (Pn 240 7 113) ] "1"))))
                                           [ IP_E
                                               [ PosAnn (Pn 242 7 115) ]
                                               "="
                                               (FuncApplExpr
                                                  [ PosAnn (Pn 244 7 117) ]
                                                  (InfixApp
                                                     [ PosAnn (Pn 244 7 117) ]
                                                     (InInfixApp
                                                        [ PosAnn (Pn 244 7 117) ]
                                                        (RefExpr
                                                           [ PosAnn (Pn 244 7 117) ]
                                                           (RName [ PosAnn (Pn 244 7 117) ] "n"))
                                                        "+"
                                                        (NumExpr [ PosAnn (Pn 248 7 121) ] "1"))))
                                           ]))))
                               (RelPred
                                  [ PosAnn (Pn 252 7 125) ]
                                  (InfixRel
                                     [ PosAnn (Pn 252 7 125) ]
                                     (InInfixRel
                                        [ PosAnn (Pn 252 7 125) ]
                                        (RefExpr
                                           [ PosAnn (Pn 252 7 125) ]
                                           (RName [ PosAnn (Pn 252 7 125) ] "m"))
                                        [ IP_E
                                            [ PosAnn (Pn 254 7 127) ]
                                            "="
                                            (RefExpr
                                               [ PosAnn (Pn 256 7 129) ]
                                               (RName [ PosAnn (Pn 256 7 129) ] "n"))
                                        ])))))
                         (ForallPred
                            [ PosAnn (Pn 258 7 131) ]
                            (SchemaTextDecl
                               [ PosAnn (Pn 260 7 133) ]
                               (DeclPart
                                  [ PosAnn (Pn 260 7 133) ]
                                  [ Declaration
                                      [ PosAnn (Pn 260 7 133) ]
                                      [ DName [ PosAnn (Pn 260 7 133) ] "n" ]
                                      (RefExpr
                                         [ PosAnn (Pn 264 7 137) ]
                                         (RName [ PosAnn (Pn 264 7 137) ] "\8469"))
                                  ]))
                            (NegPred
                               [ PosAnn (Pn 268 7 141) ]
                               (RelPred
                                  [ PosAnn (Pn 270 7 143) ]
                                  (InfixRel
                                     [ PosAnn (Pn 270 7 143) ]
                                     (InInfixRel
                                        [ PosAnn (Pn 270 7 143) ]
                                        (FuncApplExpr
                                           [ PosAnn (Pn 270 7 143) ]
                                           (InfixApp
                                              [ PosAnn (Pn 270 7 143) ]
                                              (InInfixApp
                                                 [ PosAnn (Pn 270 7 143) ]
                                                 (RefExpr
                                                    [ PosAnn (Pn 270 7 143) ]
                                                    (RName [ PosAnn (Pn 270 7 143) ] "n"))
                                                 "+"
                                                 (NumExpr [ PosAnn (Pn 274 7 147) ] "1"))))
                                        [ IP_E
                                            [ PosAnn (Pn 276 7 149) ]
                                            "="
                                            (NumExpr [ PosAnn (Pn 278 7 151) ] "0")
                                        ]))))))
                      (ForallPred
                         [ PosAnn (Pn 280 7 153) ]
                         (SchemaText
                            [ PosAnn (Pn 282 7 155) ]
                            (DeclPart
                               [ PosAnn (Pn 282 7 155) ]
                               [ Declaration
                                   [ PosAnn (Pn 282 7 155) ]
                                   [ DName [ PosAnn (Pn 282 7 155) ] "w" ]
                                   (PowerExpr
                                      [ PosAnn (Pn 286 7 159) ]
                                      (RefExpr
                                         [ PosAnn (Pn 288 7 161) ]
                                         (RName [ PosAnn (Pn 288 7 161) ] "\8469")))
                               ])
                            (AndPred
                               [ PosAnn (Pn 292 7 165) ]
                               (RelPred
                                  [ PosAnn (Pn 292 7 165) ]
                                  (InfixRel
                                     [ PosAnn (Pn 292 7 165) ]
                                     (InInfixRel
                                        [ PosAnn (Pn 292 7 165) ]
                                        (NumExpr [ PosAnn (Pn 292 7 165) ] "0")
                                        [ IP_E
                                            [ PosAnn (Pn 294 7 167) ]
                                            "\8712"
                                            (RefExpr
                                               [ PosAnn (Pn 296 7 169) ]
                                               (RName [ PosAnn (Pn 296 7 169) ] "w"))
                                        ])))
                               (ForallPred
                                  [ PosAnn (Pn 301 7 174) , ExprInParAnn ]
                                  (SchemaTextDecl
                                     [ PosAnn (Pn 303 7 176) ]
                                     (DeclPart
                                        [ PosAnn (Pn 303 7 176) ]
                                        [ Declaration
                                            [ PosAnn (Pn 303 7 176) ]
                                            [ DName [ PosAnn (Pn 303 7 176) ] "y" ]
                                            (RefExpr
                                               [ PosAnn (Pn 307 7 180) ]
                                               (RName [ PosAnn (Pn 307 7 180) ] "w"))
                                        ]))
                                  (RelPred
                                     [ PosAnn (Pn 311 7 184) ]
                                     (InfixRel
                                        [ PosAnn (Pn 311 7 184) ]
                                        (InInfixRel
                                           [ PosAnn (Pn 311 7 184) ]
                                           (FuncApplExpr
                                              [ PosAnn (Pn 311 7 184) ]
                                              (InfixApp
                                                 [ PosAnn (Pn 311 7 184) ]
                                                 (InInfixApp
                                                    [ PosAnn (Pn 311 7 184) ]
                                                    (RefExpr
                                                       [ PosAnn (Pn 311 7 184) ]
                                                       (RName [ PosAnn (Pn 311 7 184) ] "y"))
                                                    "+"
                                                    (NumExpr [ PosAnn (Pn 315 7 188) ] "1"))))
                                           [ IP_E
                                               [ PosAnn (Pn 317 7 190) ]
                                               "\8712"
                                               (RefExpr
                                                  [ PosAnn (Pn 319 7 192) ]
                                                  (RName [ PosAnn (Pn 319 7 192) ] "w"))
                                           ]))))))
                         (RelPred
                            [ PosAnn (Pn 324 7 197) ]
                            (InfixRel
                               [ PosAnn (Pn 324 7 197) ]
                               (InInfixRel
                                  [ PosAnn (Pn 324 7 197) ]
                                  (RefExpr
                                     [ PosAnn (Pn 324 7 197) ]
                                     (RName [ PosAnn (Pn 324 7 197) ] "w"))
                                  [ IP_E
                                      [ PosAnn (Pn 326 7 199) ]
                                      "="
                                      (RefExpr
                                         [ PosAnn (Pn 328 7 201) ]
                                         (RName [ PosAnn (Pn 328 7 201) ] "\8469"))
                                  ])))))
                   (ForallPred
                      [ PosAnn (Pn 330 7 203) ]
                      (SchemaTextDecl
                         [ PosAnn (Pn 332 7 205) ]
                         (DeclPart
                            [ PosAnn (Pn 332 7 205) ]
                            [ Declaration
                                [ PosAnn (Pn 332 7 205) ]
                                [ DName [ PosAnn (Pn 332 7 205) ] "m" ]
                                (RefExpr
                                   [ PosAnn (Pn 336 7 209) ]
                                   (RName [ PosAnn (Pn 336 7 209) ] "\8469"))
                            ]))
                      (RelPred
                         [ PosAnn (Pn 340 7 213) ]
                         (InfixRel
                            [ PosAnn (Pn 340 7 213) ]
                            (InInfixRel
                               [ PosAnn (Pn 340 7 213) ]
                               (FuncApplExpr
                                  [ PosAnn (Pn 340 7 213) ]
                                  (InfixApp
                                     [ PosAnn (Pn 340 7 213) ]
                                     (InInfixApp
                                        [ PosAnn (Pn 340 7 213) ]
                                        (RefExpr
                                           [ PosAnn (Pn 340 7 213) ]
                                           (RName [ PosAnn (Pn 340 7 213) ] "m"))
                                        "+"
                                        (NumExpr [ PosAnn (Pn 344 7 217) ] "0"))))
                               [ IP_E
                                   [ PosAnn (Pn 346 7 219) ]
                                   "="
                                   (RefExpr
                                      [ PosAnn (Pn 348 7 221) ]
                                      (RName [ PosAnn (Pn 348 7 221) ] "m"))
                               ])))))
                (ForallPred
                   [ PosAnn (Pn 350 7 223) ]
                   (SchemaTextDecl
                      [ PosAnn (Pn 355 7 228) ]
                      (DeclPart
                         [ PosAnn (Pn 355 7 228) ]
                         [ Declaration
                             [ PosAnn (Pn 355 7 228) ]
                             [ DName [ PosAnn (Pn 352 7 225) ] "m"
                             , DName [ PosAnn (Pn 355 7 228) ] "n"
                             ]
                             (RefExpr
                                [ PosAnn (Pn 359 7 232) ]
                                (RName [ PosAnn (Pn 359 7 232) ] "\8469"))
                         ]))
                   (RelPred
                      [ PosAnn (Pn 363 7 236) ]
                      (InfixRel
                         [ PosAnn (Pn 363 7 236) ]
                         (InInfixRel
                            [ PosAnn (Pn 363 7 236) ]
                            (FuncApplExpr
                               [ PosAnn (Pn 363 7 236) ]
                               (InfixApp
                                  [ PosAnn (Pn 363 7 236) ]
                                  (InInfixApp
                                     [ PosAnn (Pn 363 7 236) ]
                                     (RefExpr
                                        [ PosAnn (Pn 363 7 236) ]
                                        (RName [ PosAnn (Pn 363 7 236) ] "m"))
                                     "+"
                                     (FuncApplExpr
                                        [ PosAnn (Pn 368 7 241) , ExprInParAnn ]
                                        (InfixApp
                                           [ PosAnn (Pn 368 7 241) ]
                                           (InInfixApp
                                              [ PosAnn (Pn 368 7 241) ]
                                              (RefExpr
                                                 [ PosAnn (Pn 368 7 241) ]
                                                 (RName [ PosAnn (Pn 368 7 241) ] "n"))
                                              "+"
                                              (NumExpr [ PosAnn (Pn 372 7 245) ] "1")))))))
                            [ IP_E
                                [ PosAnn (Pn 375 7 248) ]
                                "="
                                (FuncApplExpr
                                   [ PosAnn (Pn 378 7 251) ]
                                   (InfixApp
                                      [ PosAnn (Pn 378 7 251) ]
                                      (InInfixApp
                                         [ PosAnn (Pn 378 7 251) ]
                                         (FuncApplExpr
                                            [ PosAnn (Pn 378 7 251) , ExprInParAnn ]
                                            (InfixApp
                                               [ PosAnn (Pn 378 7 251) ]
                                               (InInfixApp
                                                  [ PosAnn (Pn 378 7 251) ]
                                                  (RefExpr
                                                     [ PosAnn (Pn 378 7 251) ]
                                                     (RName [ PosAnn (Pn 378 7 251) ] "m"))
                                                  "+"
                                                  (RefExpr
                                                     [ PosAnn (Pn 382 7 255) ]
                                                     (RName [ PosAnn (Pn 382 7 255) ] "n")))))
                                         "+"
                                         (NumExpr [ PosAnn (Pn 387 7 260) ] "1"))))
                            ]))))))
          "\8233"
      ]
  ]


[Linearized concrete tree]

"─" section "prelude" " "
 "─" generic ("ℙ" _)" "
 "─" ["𝔸"]" "
 "╷" "ℕ" : ℙ "𝔸" " "
 "╷" "number_literal_0" : "ℕ" ;  "number_literal_1" : "ℕ" " "
 "─" function "30" leftassoc (_ "+" _)" "
 "╷" _ "+" _ : ℙ (("𝔸" × "𝔸" )  × "𝔸" )  | ∀ "m", "n" : "ℕ" ∃↘1↖ "p" : (_ "+" _)"p" . "1" "=" ("m", "n")∧
 ∀ "m", "n" : "ℕ" ("m" "+" "n" )  "∈" "ℕ" ∧
 ∀ "m", "n" : "ℕ" | ("m" "+" "1" )  "=" ("n" "+" "1" )  "m" "=" "n" ∧
 ∀ "n" : "ℕ" ¬ ("n" "+" "1" )  "=" "0" ∧
 ∀ "w" : ℙ "ℕ" | "0" "∈" "w" ∧
 ∀ "y" : "w" ("y" "+" "1" )  "∈" "w" "w" "=" "ℕ" ∧
 ∀ "m" : "ℕ" ("m" "+" "0" )  "=" "m" ∧
 ∀ "m", "n" : "ℕ" ("m" "+" ("n" "+" "1" )  )  "=" (("m" "+" "n" )  "+" "1" )  " "
```

##### <a name="latex_o_syn_1">Parse specificaitons in Latex and output stage 1
```
$ ParseISOZ res/specs/ISOZ/toolkits/prelude.tex -s 0x04

SpecSect
  [ SchNameMapAnn (fromList [])
  , OpMapAnn
      (fromList
         [ ( "+" , "function:30:leftassoc" )
         , ( "\215" , "generic:8:leftassoc" )
         , ( "\8473" , "generic::" )
         ])
  , PosAnn (Pn 0 1 1)
  ]
  [ BaseSection
      [ PosAnn (Pn 0 1 1) ]
      "\9472"
      "prelude"
      "\8233"
      [ OperatorPara
          [ PosAnn (Pn 20 2 3) ]
          (GenericTemplate
             [ PosAnn (Pn 20 2 3) ]
             (PrefixCatTemplate
                [ PosAnn (Pn 28 2 11) ]
                (PrefixTemplate
                   [ PosAnn (Pn 28 2 11) ]
                   (PrePrefixName [ PosAnn (Pn 29 2 12) ] "\8473"))))
      , GivenPara [ PosAnn (Pn 36 3 2) ] [ "\120120" ]
      , AxdefPara
          [ PosAnn (Pn 41 4 1) ]
          "\9591"
          (SchemaTextDecl
             [ PosAnn (Pn 42 4 2) ]
             (DeclPart
                [ PosAnn (Pn 42 4 2) ]
                [ Declaration
                    [ PosAnn (Pn 42 4 2) ]
                    [ DName [ PosAnn (Pn 42 4 2) ] "\8469" ]
                    (PowerExpr
                       [ PosAnn (Pn 46 4 6) ]
                       (RefExpr
                          [ PosAnn (Pn 48 4 8) ] (RName [ PosAnn (Pn 48 4 8) ] "\120120")))
                ]))
          "\8233"
      , AxdefPara
          [ PosAnn (Pn 51 5 1) ]
          "\9591"
          (SchemaTextDecl
             [ PosAnn (Pn 52 5 2) ]
             (DeclPart
                [ PosAnn (Pn 52 5 2) ]
                [ Declaration
                    [ PosAnn (Pn 52 5 2) ]
                    [ DName [ PosAnn (Pn 52 5 2) ] "number_literal_0" ]
                    (RefExpr
                       [ PosAnn (Pn 71 5 21) ] (RName [ PosAnn (Pn 71 5 21) ] "\8469"))
                , Declaration
                    [ PosAnn (Pn 73 5 23) ]
                    [ DName [ PosAnn (Pn 73 5 23) ] "number_literal_1" ]
                    (RefExpr
                       [ PosAnn (Pn 92 5 42) ] (RName [ PosAnn (Pn 92 5 42) ] "\8469"))
                ]))
          "\8233"
      , OperatorPara
          [ PosAnn (Pn 97 6 3) ]
          (FunctionTemplate
             [ PosAnn (Pn 97 6 3) ]
             (InfixCatTemplate
                [ PosAnn (Pn 106 6 12) ]
                (Prec [ PosAnn (Pn 106 6 12) ] "30")
                (LeftAssoc [ PosAnn (Pn 109 6 15) ])
                (InfixTemplate
                   [ PosAnn (Pn 119 6 25) ]
                   (InInfixName [ PosAnn (Pn 120 6 26) ] "+"))))
      , AxdefPara
          [ PosAnn (Pn 128 7 1) ]
          "\9591"
          (SchemaText
             [ PosAnn (Pn 129 7 2) ]
             (DeclPart
                [ PosAnn (Pn 129 7 2) ]
                [ Declaration
                    [ PosAnn (Pn 129 7 2) ]
                    [ OpName
                        [ PosAnn (Pn 129 7 2) ]
                        (InfixOpName
                           [ PosAnn (Pn 129 7 2) ] (InInfixName [ PosAnn (Pn 129 7 2) ] "+"))
                    ]
                    (PowerExpr
                       [ PosAnn (Pn 137 7 10) ]
                       (ProdExpr
                          [ PosAnn (Pn 141 7 14) , ParserParDepthAnn 1 , ExprInParAnn ]
                          [ ProdExpr
                              [ PosAnn (Pn 141 7 14) , ParserParDepthAnn 0 , ExprInParAnn ]
                              [ RefExpr
                                  [ PosAnn (Pn 141 7 14) ]
                                  (RName [ PosAnn (Pn 141 7 14) ] "\120120")
                              , RefExpr
                                  [ PosAnn (Pn 145 7 18) ]
                                  (RName [ PosAnn (Pn 145 7 18) ] "\120120")
                              ]
                          , RefExpr
                              [ PosAnn (Pn 150 7 23) ] (RName [ PosAnn (Pn 150 7 23) ] "\120120")
                          ]))
                ])
             (AndPred
                [ PosAnn (Pn 155 7 28) ]
                (AndPred
                   [ PosAnn (Pn 155 7 28) ]
                   (AndPred
                      [ PosAnn (Pn 155 7 28) ]
                      (AndPred
                         [ PosAnn (Pn 155 7 28) ]
                         (AndPred
                            [ PosAnn (Pn 155 7 28) ]
                            (AndPred
                               [ PosAnn (Pn 155 7 28) ]
                               (ForallPred
                                  [ PosAnn (Pn 155 7 28) ]
                                  (SchemaTextDecl
                                     [ PosAnn (Pn 160 7 33) ]
                                     (DeclPart
                                        [ PosAnn (Pn 160 7 33) ]
                                        [ Declaration
                                            [ PosAnn (Pn 160 7 33) ]
                                            [ DName [ PosAnn (Pn 157 7 30) ] "m"
                                            , DName [ PosAnn (Pn 160 7 33) ] "n"
                                            ]
                                            (RefExpr
                                               [ PosAnn (Pn 164 7 37) ]
                                               (RName [ PosAnn (Pn 164 7 37) ] "\8469"))
                                        ]))
                                  (Exists1Pred
                                     [ PosAnn (Pn 168 7 41) ]
                                     (SchemaTextDecl
                                        [ PosAnn (Pn 173 7 46) ]
                                        (DeclPart
                                           [ PosAnn (Pn 173 7 46) ]
                                           [ Declaration
                                               [ PosAnn (Pn 173 7 46) ]
                                               [ DName [ PosAnn (Pn 173 7 46) ] "p" ]
                                               (RefExpr
                                                  [ PosAnn (Pn 177 7 50) ]
                                                  (OpRName
                                                     [ PosAnn (Pn 177 7 50) ]
                                                     (InfixOpName
                                                        [ PosAnn (Pn 178 7 51) ]
                                                        (InInfixName
                                                           [ PosAnn (Pn 178 7 51) ] "+"))))
                                           ]))
                                     (RelPred
                                        [ PosAnn (Pn 187 7 60) ]
                                        (InfixRel
                                           [ PosAnn (Pn 187 7 60) ]
                                           (InInfixRel
                                              [ PosAnn (Pn 187 7 60) ]
                                              (TupleSelExpr
                                                 [ PosAnn (Pn 187 7 60) ]
                                                 (RefExpr
                                                    [ PosAnn (Pn 187 7 60) ]
                                                    (RName [ PosAnn (Pn 187 7 60) ] "p"))
                                                 "1")
                                              [ IP_E
                                                  [ PosAnn (Pn 191 7 64) ]
                                                  "="
                                                  (TupleExtExpr
                                                     [ PosAnn (Pn 193 7 66) ]
                                                     (RefExpr
                                                        [ PosAnn (Pn 194 7 67) ]
                                                        (RName [ PosAnn (Pn 194 7 67) ] "m"))
                                                     [ RefExpr
                                                         [ PosAnn (Pn 197 7 70) ]
                                                         (RName [ PosAnn (Pn 197 7 70) ] "n")
                                                     ])
                                              ])))))
                               (ForallPred
                                  [ PosAnn (Pn 200 7 73) ]
                                  (SchemaTextDecl
                                     [ PosAnn (Pn 205 7 78) ]
                                     (DeclPart
                                        [ PosAnn (Pn 205 7 78) ]
                                        [ Declaration
                                            [ PosAnn (Pn 205 7 78) ]
                                            [ DName [ PosAnn (Pn 202 7 75) ] "m"
                                            , DName [ PosAnn (Pn 205 7 78) ] "n"
                                            ]
                                            (RefExpr
                                               [ PosAnn (Pn 209 7 82) ]
                                               (RName [ PosAnn (Pn 209 7 82) ] "\8469"))
                                        ]))
                                  (RelPred
                                     [ PosAnn (Pn 213 7 86) ]
                                     (InfixRel
                                        [ PosAnn (Pn 213 7 86) ]
                                        (InInfixRel
                                           [ PosAnn (Pn 213 7 86) ]
                                           (FuncApplExpr
                                              [ PosAnn (Pn 213 7 86) ]
                                              (InfixApp
                                                 [ PosAnn (Pn 213 7 86) ]
                                                 (InInfixApp
                                                    [ PosAnn (Pn 213 7 86) ]
                                                    (RefExpr
                                                       [ PosAnn (Pn 213 7 86) ]
                                                       (RName [ PosAnn (Pn 213 7 86) ] "m"))
                                                    "+"
                                                    (RefExpr
                                                       [ PosAnn (Pn 217 7 90) ]
                                                       (RName [ PosAnn (Pn 217 7 90) ] "n")))))
                                           [ IP_E
                                               [ PosAnn (Pn 219 7 92) ]
                                               "\8712"
                                               (RefExpr
                                                  [ PosAnn (Pn 221 7 94) ]
                                                  (RName [ PosAnn (Pn 221 7 94) ] "\8469"))
                                           ])))))
                            (ForallPred
                               [ PosAnn (Pn 223 7 96) ]
                               (SchemaText
                                  [ PosAnn (Pn 228 7 101) ]
                                  (DeclPart
                                     [ PosAnn (Pn 228 7 101) ]
                                     [ Declaration
                                         [ PosAnn (Pn 228 7 101) ]
                                         [ DName [ PosAnn (Pn 225 7 98) ] "m"
                                         , DName [ PosAnn (Pn 228 7 101) ] "n"
                                         ]
                                         (RefExpr
                                            [ PosAnn (Pn 232 7 105) ]
                                            (RName [ PosAnn (Pn 232 7 105) ] "\8469"))
                                     ])
                                  (RelPred
                                     [ PosAnn (Pn 236 7 109) ]
                                     (InfixRel
                                        [ PosAnn (Pn 236 7 109) ]
                                        (InInfixRel
                                           [ PosAnn (Pn 236 7 109) ]
                                           (FuncApplExpr
                                              [ PosAnn (Pn 236 7 109) ]
                                              (InfixApp
                                                 [ PosAnn (Pn 236 7 109) ]
                                                 (InInfixApp
                                                    [ PosAnn (Pn 236 7 109) ]
                                                    (RefExpr
                                                       [ PosAnn (Pn 236 7 109) ]
                                                       (RName [ PosAnn (Pn 236 7 109) ] "m"))
                                                    "+"
                                                    (NumExpr [ PosAnn (Pn 240 7 113) ] "1"))))
                                           [ IP_E
                                               [ PosAnn (Pn 242 7 115) ]
                                               "="
                                               (FuncApplExpr
                                                  [ PosAnn (Pn 244 7 117) ]
                                                  (InfixApp
                                                     [ PosAnn (Pn 244 7 117) ]
                                                     (InInfixApp
                                                        [ PosAnn (Pn 244 7 117) ]
                                                        (RefExpr
                                                           [ PosAnn (Pn 244 7 117) ]
                                                           (RName [ PosAnn (Pn 244 7 117) ] "n"))
                                                        "+"
                                                        (NumExpr [ PosAnn (Pn 248 7 121) ] "1"))))
                                           ]))))
                               (RelPred
                                  [ PosAnn (Pn 252 7 125) ]
                                  (InfixRel
                                     [ PosAnn (Pn 252 7 125) ]
                                     (InInfixRel
                                        [ PosAnn (Pn 252 7 125) ]
                                        (RefExpr
                                           [ PosAnn (Pn 252 7 125) ]
                                           (RName [ PosAnn (Pn 252 7 125) ] "m"))
                                        [ IP_E
                                            [ PosAnn (Pn 254 7 127) ]
                                            "="
                                            (RefExpr
                                               [ PosAnn (Pn 256 7 129) ]
                                               (RName [ PosAnn (Pn 256 7 129) ] "n"))
                                        ])))))
                         (ForallPred
                            [ PosAnn (Pn 258 7 131) ]
                            (SchemaTextDecl
                               [ PosAnn (Pn 260 7 133) ]
                               (DeclPart
                                  [ PosAnn (Pn 260 7 133) ]
                                  [ Declaration
                                      [ PosAnn (Pn 260 7 133) ]
                                      [ DName [ PosAnn (Pn 260 7 133) ] "n" ]
                                      (RefExpr
                                         [ PosAnn (Pn 264 7 137) ]
                                         (RName [ PosAnn (Pn 264 7 137) ] "\8469"))
                                  ]))
                            (NegPred
                               [ PosAnn (Pn 268 7 141) ]
                               (RelPred
                                  [ PosAnn (Pn 270 7 143) ]
                                  (InfixRel
                                     [ PosAnn (Pn 270 7 143) ]
                                     (InInfixRel
                                        [ PosAnn (Pn 270 7 143) ]
                                        (FuncApplExpr
                                           [ PosAnn (Pn 270 7 143) ]
                                           (InfixApp
                                              [ PosAnn (Pn 270 7 143) ]
                                              (InInfixApp
                                                 [ PosAnn (Pn 270 7 143) ]
                                                 (RefExpr
                                                    [ PosAnn (Pn 270 7 143) ]
                                                    (RName [ PosAnn (Pn 270 7 143) ] "n"))
                                                 "+"
                                                 (NumExpr [ PosAnn (Pn 274 7 147) ] "1"))))
                                        [ IP_E
                                            [ PosAnn (Pn 276 7 149) ]
                                            "="
                                            (NumExpr [ PosAnn (Pn 278 7 151) ] "0")
                                        ]))))))
                      (ForallPred
                         [ PosAnn (Pn 280 7 153) ]
                         (SchemaText
                            [ PosAnn (Pn 282 7 155) ]
                            (DeclPart
                               [ PosAnn (Pn 282 7 155) ]
                               [ Declaration
                                   [ PosAnn (Pn 282 7 155) ]
                                   [ DName [ PosAnn (Pn 282 7 155) ] "w" ]
                                   (PowerExpr
                                      [ PosAnn (Pn 286 7 159) ]
                                      (RefExpr
                                         [ PosAnn (Pn 288 7 161) ]
                                         (RName [ PosAnn (Pn 288 7 161) ] "\8469")))
                               ])
                            (AndPred
                               [ PosAnn (Pn 292 7 165) ]
                               (RelPred
                                  [ PosAnn (Pn 292 7 165) ]
                                  (InfixRel
                                     [ PosAnn (Pn 292 7 165) ]
                                     (InInfixRel
                                        [ PosAnn (Pn 292 7 165) ]
                                        (NumExpr [ PosAnn (Pn 292 7 165) ] "0")
                                        [ IP_E
                                            [ PosAnn (Pn 294 7 167) ]
                                            "\8712"
                                            (RefExpr
                                               [ PosAnn (Pn 296 7 169) ]
                                               (RName [ PosAnn (Pn 296 7 169) ] "w"))
                                        ])))
                               (ForallPred
                                  [ PosAnn (Pn 301 7 174) , ExprInParAnn ]
                                  (SchemaTextDecl
                                     [ PosAnn (Pn 303 7 176) ]
                                     (DeclPart
                                        [ PosAnn (Pn 303 7 176) ]
                                        [ Declaration
                                            [ PosAnn (Pn 303 7 176) ]
                                            [ DName [ PosAnn (Pn 303 7 176) ] "y" ]
                                            (RefExpr
                                               [ PosAnn (Pn 307 7 180) ]
                                               (RName [ PosAnn (Pn 307 7 180) ] "w"))
                                        ]))
                                  (RelPred
                                     [ PosAnn (Pn 311 7 184) ]
                                     (InfixRel
                                        [ PosAnn (Pn 311 7 184) ]
                                        (InInfixRel
                                           [ PosAnn (Pn 311 7 184) ]
                                           (FuncApplExpr
                                              [ PosAnn (Pn 311 7 184) ]
                                              (InfixApp
                                                 [ PosAnn (Pn 311 7 184) ]
                                                 (InInfixApp
                                                    [ PosAnn (Pn 311 7 184) ]
                                                    (RefExpr
                                                       [ PosAnn (Pn 311 7 184) ]
                                                       (RName [ PosAnn (Pn 311 7 184) ] "y"))
                                                    "+"
                                                    (NumExpr [ PosAnn (Pn 315 7 188) ] "1"))))
                                           [ IP_E
                                               [ PosAnn (Pn 317 7 190) ]
                                               "\8712"
                                               (RefExpr
                                                  [ PosAnn (Pn 319 7 192) ]
                                                  (RName [ PosAnn (Pn 319 7 192) ] "w"))
                                           ]))))))
                         (RelPred
                            [ PosAnn (Pn 324 7 197) ]
                            (InfixRel
                               [ PosAnn (Pn 324 7 197) ]
                               (InInfixRel
                                  [ PosAnn (Pn 324 7 197) ]
                                  (RefExpr
                                     [ PosAnn (Pn 324 7 197) ]
                                     (RName [ PosAnn (Pn 324 7 197) ] "w"))
                                  [ IP_E
                                      [ PosAnn (Pn 326 7 199) ]
                                      "="
                                      (RefExpr
                                         [ PosAnn (Pn 328 7 201) ]
                                         (RName [ PosAnn (Pn 328 7 201) ] "\8469"))
                                  ])))))
                   (ForallPred
                      [ PosAnn (Pn 330 7 203) ]
                      (SchemaTextDecl
                         [ PosAnn (Pn 332 7 205) ]
                         (DeclPart
                            [ PosAnn (Pn 332 7 205) ]
                            [ Declaration
                                [ PosAnn (Pn 332 7 205) ]
                                [ DName [ PosAnn (Pn 332 7 205) ] "m" ]
                                (RefExpr
                                   [ PosAnn (Pn 336 7 209) ]
                                   (RName [ PosAnn (Pn 336 7 209) ] "\8469"))
                            ]))
                      (RelPred
                         [ PosAnn (Pn 340 7 213) ]
                         (InfixRel
                            [ PosAnn (Pn 340 7 213) ]
                            (InInfixRel
                               [ PosAnn (Pn 340 7 213) ]
                               (FuncApplExpr
                                  [ PosAnn (Pn 340 7 213) ]
                                  (InfixApp
                                     [ PosAnn (Pn 340 7 213) ]
                                     (InInfixApp
                                        [ PosAnn (Pn 340 7 213) ]
                                        (RefExpr
                                           [ PosAnn (Pn 340 7 213) ]
                                           (RName [ PosAnn (Pn 340 7 213) ] "m"))
                                        "+"
                                        (NumExpr [ PosAnn (Pn 344 7 217) ] "0"))))
                               [ IP_E
                                   [ PosAnn (Pn 346 7 219) ]
                                   "="
                                   (RefExpr
                                      [ PosAnn (Pn 348 7 221) ]
                                      (RName [ PosAnn (Pn 348 7 221) ] "m"))
                               ])))))
                (ForallPred
                   [ PosAnn (Pn 350 7 223) ]
                   (SchemaTextDecl
                      [ PosAnn (Pn 355 7 228) ]
                      (DeclPart
                         [ PosAnn (Pn 355 7 228) ]
                         [ Declaration
                             [ PosAnn (Pn 355 7 228) ]
                             [ DName [ PosAnn (Pn 352 7 225) ] "m"
                             , DName [ PosAnn (Pn 355 7 228) ] "n"
                             ]
                             (RefExpr
                                [ PosAnn (Pn 359 7 232) ]
                                (RName [ PosAnn (Pn 359 7 232) ] "\8469"))
                         ]))
                   (RelPred
                      [ PosAnn (Pn 363 7 236) ]
                      (InfixRel
                         [ PosAnn (Pn 363 7 236) ]
                         (InInfixRel
                            [ PosAnn (Pn 363 7 236) ]
                            (FuncApplExpr
                               [ PosAnn (Pn 363 7 236) ]
                               (InfixApp
                                  [ PosAnn (Pn 363 7 236) ]
                                  (InInfixApp
                                     [ PosAnn (Pn 363 7 236) ]
                                     (RefExpr
                                        [ PosAnn (Pn 363 7 236) ]
                                        (RName [ PosAnn (Pn 363 7 236) ] "m"))
                                     "+"
                                     (FuncApplExpr
                                        [ PosAnn (Pn 368 7 241) , ExprInParAnn ]
                                        (InfixApp
                                           [ PosAnn (Pn 368 7 241) ]
                                           (InInfixApp
                                              [ PosAnn (Pn 368 7 241) ]
                                              (RefExpr
                                                 [ PosAnn (Pn 368 7 241) ]
                                                 (RName [ PosAnn (Pn 368 7 241) ] "n"))
                                              "+"
                                              (NumExpr [ PosAnn (Pn 372 7 245) ] "1")))))))
                            [ IP_E
                                [ PosAnn (Pn 375 7 248) ]
                                "="
                                (FuncApplExpr
                                   [ PosAnn (Pn 378 7 251) ]
                                   (InfixApp
                                      [ PosAnn (Pn 378 7 251) ]
                                      (InInfixApp
                                         [ PosAnn (Pn 378 7 251) ]
                                         (FuncApplExpr
                                            [ PosAnn (Pn 378 7 251) , ExprInParAnn ]
                                            (InfixApp
                                               [ PosAnn (Pn 378 7 251) ]
                                               (InInfixApp
                                                  [ PosAnn (Pn 378 7 251) ]
                                                  (RefExpr
                                                     [ PosAnn (Pn 378 7 251) ]
                                                     (RName [ PosAnn (Pn 378 7 251) ] "m"))
                                                  "+"
                                                  (RefExpr
                                                     [ PosAnn (Pn 382 7 255) ]
                                                     (RName [ PosAnn (Pn 382 7 255) ] "n")))))
                                         "+"
                                         (NumExpr [ PosAnn (Pn 387 7 260) ] "1"))))
                            ]))))))
          "\8233"
      ]
  ]


[Linearized tree (Step 1: )]

"─" section "prelude" " "
 generic ("ℙ" _)
 ["𝔸"]
 "╷" "ℕ" : ℙ "𝔸" " "
 "╷" "number_literal_0" : "ℕ" ;  "number_literal_1" : "ℕ" " "
 function "30" leftassoc (_ "+" _)
 "╷" _ "+" _ : ℙ (("𝔸" × "𝔸" )  × "𝔸" )  | ∀ "m", "n" : "ℕ" ∃↘1↖ "p" : (_ "+" _)"p" . "1" "=" ("m", "n")∧
 ∀ "m", "n" : "ℕ" ("m" "+" "n" )  "∈" "ℕ" ∧
 ∀ "m", "n" : "ℕ" | ("m" "+" "1" )  "=" ("n" "+" "1" )  "m" "=" "n" ∧
 ∀ "n" : "ℕ" ¬ ("n" "+" "1" )  "=" "0" ∧
 ∀ "w" : ℙ "ℕ" | "0" "∈" "w" ∧
 ∀ "y" : "w" ("y" "+" "1" )  "∈" "w" "w" "=" "ℕ" ∧
 ∀ "m" : "ℕ" ("m" "+" "0" )  "=" "m" ∧
 ∀ "m", "n" : "ℕ" ("m" "+" ("n" "+" "1" )  )  "=" (("m" "+" "n" )  "+" "1" )  " "
```

##### <a name="latex_o_syn_2">Parse specificaitons in Latex and output stage 2
```
$ ParseISOZ res/specs/ISOZ/toolkits/prelude.tex -s 0x08

[Syntactically Transformed tree (Step 2: Expression Transformation)]


Right
  (SpecSect
     [ SchNameMapAnn (fromList [])
     , OpMapAnn
         (fromList
            [ ( "+" , "function:30:leftassoc" )
            , ( "\215" , "generic:8:leftassoc" )
            , ( "\8473" , "generic::" )
            ])
     , PosAnn (Pn 0 1 1)
     ]
     [ BaseSection
         [ PosAnn (Pn 0 1 1) ]
         "\9472"
         "prelude"
         "\8233"
         [ OperatorPara
             [ PosAnn (Pn 20 2 3) ]
             (GenericTemplate
                [ PosAnn (Pn 20 2 3) ]
                (PrefixCatTemplate
                   [ PosAnn (Pn 28 2 11) ]
                   (PrefixTemplate
                      [ PosAnn (Pn 28 2 11) ]
                      (PrePrefixName [ PosAnn (Pn 29 2 12) ] "\8473"))))
         , GivenPara [ PosAnn (Pn 36 3 2) ] [ "\120120" ]
         , AxdefPara
             [ PosAnn (Pn 41 4 1) ]
             "\9591"
             (SchemaTextDecl
                [ PosAnn (Pn 42 4 2) ]
                (DeclPart
                   [ PosAnn (Pn 42 4 2) ]
                   [ Declaration
                       [ PosAnn (Pn 42 4 2) ]
                       [ DName [ PosAnn (Pn 42 4 2) ] "\8469" ]
                       (PowerExpr
                          [ PosAnn (Pn 46 4 6) ]
                          (RefExpr
                             [ PosAnn (Pn 48 4 8) ] (RName [ PosAnn (Pn 48 4 8) ] "\120120")))
                   ]))
             "\8233"
         , AxdefPara
             [ PosAnn (Pn 51 5 1) ]
             "\9591"
             (SchemaTextDecl
                [ PosAnn (Pn 52 5 2) ]
                (DeclPart
                   [ PosAnn (Pn 52 5 2) ]
                   [ Declaration
                       [ PosAnn (Pn 52 5 2) ]
                       [ DName [ PosAnn (Pn 52 5 2) ] "number_literal_0" ]
                       (RefExpr
                          [ PosAnn (Pn 71 5 21) ] (RName [ PosAnn (Pn 71 5 21) ] "\8469"))
                   , Declaration
                       [ PosAnn (Pn 73 5 23) ]
                       [ DName [ PosAnn (Pn 73 5 23) ] "number_literal_1" ]
                       (RefExpr
                          [ PosAnn (Pn 92 5 42) ] (RName [ PosAnn (Pn 92 5 42) ] "\8469"))
                   ]))
             "\8233"
         , OperatorPara
             [ PosAnn (Pn 97 6 3) ]
             (FunctionTemplate
                [ PosAnn (Pn 97 6 3) ]
                (InfixCatTemplate
                   [ PosAnn (Pn 106 6 12) ]
                   (Prec [ PosAnn (Pn 106 6 12) ] "30")
                   (LeftAssoc [ PosAnn (Pn 109 6 15) ])
                   (InfixTemplate
                      [ PosAnn (Pn 119 6 25) ]
                      (InInfixName [ PosAnn (Pn 120 6 26) ] "+"))))
         , AxdefPara
             [ PosAnn (Pn 128 7 1) ]
             "\9591"
             (SchemaText
                [ PosAnn (Pn 129 7 2) ]
                (DeclPart
                   [ PosAnn (Pn 129 7 2) ]
                   [ Declaration
                       [ PosAnn (Pn 129 7 2) ]
                       [ OpName
                           [ PosAnn (Pn 129 7 2) ]
                           (InfixOpName
                              [ PosAnn (Pn 129 7 2) ] (InInfixName [ PosAnn (Pn 129 7 2) ] "+"))
                       ]
                       (PowerExpr
                          [ PosAnn (Pn 137 7 10) ]
                          (ProdExpr
                             [ PosAnn (Pn 141 7 14) , ParserParDepthAnn 1 ]
                             [ ProdExpr
                                 [ PosAnn (Pn 141 7 14) , ParserParDepthAnn 0 ]
                                 [ RefExpr
                                     [ PosAnn (Pn 141 7 14) ]
                                     (RName [ PosAnn (Pn 141 7 14) ] "\120120")
                                 , RefExpr
                                     [ PosAnn (Pn 145 7 18) ]
                                     (RName [ PosAnn (Pn 145 7 18) ] "\120120")
                                 ]
                             , RefExpr
                                 [ PosAnn (Pn 150 7 23) ] (RName [ PosAnn (Pn 150 7 23) ] "\120120")
                             ]))
                   ])
                (AndPred
                   [ PosAnn (Pn 155 7 28) ]
                   (AndPred
                      [ PosAnn (Pn 155 7 28) ]
                      (AndPred
                         [ PosAnn (Pn 155 7 28) ]
                         (AndPred
                            [ PosAnn (Pn 155 7 28) ]
                            (AndPred
                               [ PosAnn (Pn 155 7 28) ]
                               (AndPred
                                  [ PosAnn (Pn 155 7 28) ]
                                  (ForallPred
                                     [ PosAnn (Pn 155 7 28) ]
                                     (SchemaTextDecl
                                        [ PosAnn (Pn 160 7 33) ]
                                        (DeclPart
                                           [ PosAnn (Pn 160 7 33) ]
                                           [ Declaration
                                               [ PosAnn (Pn 160 7 33) ]
                                               [ DName [ PosAnn (Pn 157 7 30) ] "m"
                                               , DName [ PosAnn (Pn 160 7 33) ] "n"
                                               ]
                                               (RefExpr
                                                  [ PosAnn (Pn 164 7 37) ]
                                                  (RName [ PosAnn (Pn 164 7 37) ] "\8469"))
                                           ]))
                                     (Exists1Pred
                                        [ PosAnn (Pn 168 7 41) ]
                                        (SchemaTextDecl
                                           [ PosAnn (Pn 173 7 46) ]
                                           (DeclPart
                                              [ PosAnn (Pn 173 7 46) ]
                                              [ Declaration
                                                  [ PosAnn (Pn 173 7 46) ]
                                                  [ DName [ PosAnn (Pn 173 7 46) ] "p" ]
                                                  (RefExpr
                                                     [ PosAnn (Pn 177 7 50) ]
                                                     (OpRName
                                                        [ PosAnn (Pn 177 7 50) ]
                                                        (InfixOpName
                                                           [ PosAnn (Pn 178 7 51) ]
                                                           (InInfixName
                                                              [ PosAnn (Pn 178 7 51) ] "+"))))
                                              ]))
                                        (RelPred
                                           [ PosAnn (Pn 187 7 60) ]
                                           (InfixRel
                                              [ PosAnn (Pn 187 7 60) ]
                                              (InInfixRel
                                                 [ PosAnn (Pn 187 7 60) ]
                                                 (TupleSelExpr
                                                    [ PosAnn (Pn 187 7 60) ]
                                                    (RefExpr
                                                       [ PosAnn (Pn 187 7 60) ]
                                                       (RName [ PosAnn (Pn 187 7 60) ] "p"))
                                                    "1")
                                                 [ IP_E
                                                     [ PosAnn (Pn 191 7 64) ]
                                                     "="
                                                     (TupleExtExpr
                                                        [ PosAnn (Pn 193 7 66) ]
                                                        (RefExpr
                                                           [ PosAnn (Pn 194 7 67) ]
                                                           (RName [ PosAnn (Pn 194 7 67) ] "m"))
                                                        [ RefExpr
                                                            [ PosAnn (Pn 197 7 70) ]
                                                            (RName [ PosAnn (Pn 197 7 70) ] "n")
                                                        ])
                                                 ])))))
                                  (ForallPred
                                     [ PosAnn (Pn 200 7 73) ]
                                     (SchemaTextDecl
                                        [ PosAnn (Pn 205 7 78) ]
                                        (DeclPart
                                           [ PosAnn (Pn 205 7 78) ]
                                           [ Declaration
                                               [ PosAnn (Pn 205 7 78) ]
                                               [ DName [ PosAnn (Pn 202 7 75) ] "m"
                                               , DName [ PosAnn (Pn 205 7 78) ] "n"
                                               ]
                                               (RefExpr
                                                  [ PosAnn (Pn 209 7 82) ]
                                                  (RName [ PosAnn (Pn 209 7 82) ] "\8469"))
                                           ]))
                                     (RelPred
                                        [ PosAnn (Pn 213 7 86) ]
                                        (InfixRel
                                           [ PosAnn (Pn 213 7 86) ]
                                           (InInfixRel
                                              [ PosAnn (Pn 213 7 86) ]
                                              (FuncApplExpr
                                                 [ PosAnn (Pn 213 7 86) ]
                                                 (InfixApp
                                                    [ PosAnn (Pn 213 7 86) ]
                                                    (InInfixApp
                                                       [ PosAnn (Pn 213 7 86) ]
                                                       (RefExpr
                                                          [ PosAnn (Pn 213 7 86) ]
                                                          (RName [ PosAnn (Pn 213 7 86) ] "m"))
                                                       "+"
                                                       (RefExpr
                                                          [ PosAnn (Pn 217 7 90) ]
                                                          (RName [ PosAnn (Pn 217 7 90) ] "n")))))
                                              [ IP_E
                                                  [ PosAnn (Pn 219 7 92) ]
                                                  "\8712"
                                                  (RefExpr
                                                     [ PosAnn (Pn 221 7 94) ]
                                                     (RName [ PosAnn (Pn 221 7 94) ] "\8469"))
                                              ])))))
                               (ForallPred
                                  [ PosAnn (Pn 223 7 96) ]
                                  (SchemaText
                                     [ PosAnn (Pn 228 7 101) ]
                                     (DeclPart
                                        [ PosAnn (Pn 228 7 101) ]
                                        [ Declaration
                                            [ PosAnn (Pn 228 7 101) ]
                                            [ DName [ PosAnn (Pn 225 7 98) ] "m"
                                            , DName [ PosAnn (Pn 228 7 101) ] "n"
                                            ]
                                            (RefExpr
                                               [ PosAnn (Pn 232 7 105) ]
                                               (RName [ PosAnn (Pn 232 7 105) ] "\8469"))
                                        ])
                                     (RelPred
                                        [ PosAnn (Pn 236 7 109) ]
                                        (InfixRel
                                           [ PosAnn (Pn 236 7 109) ]
                                           (InInfixRel
                                              [ PosAnn (Pn 236 7 109) ]
                                              (FuncApplExpr
                                                 [ PosAnn (Pn 236 7 109) ]
                                                 (InfixApp
                                                    [ PosAnn (Pn 236 7 109) ]
                                                    (InInfixApp
                                                       [ PosAnn (Pn 236 7 109) ]
                                                       (RefExpr
                                                          [ PosAnn (Pn 236 7 109) ]
                                                          (RName [ PosAnn (Pn 236 7 109) ] "m"))
                                                       "+"
                                                       (NumExpr [ PosAnn (Pn 240 7 113) ] "1"))))
                                              [ IP_E
                                                  [ PosAnn (Pn 242 7 115) ]
                                                  "="
                                                  (FuncApplExpr
                                                     [ PosAnn (Pn 244 7 117) ]
                                                     (InfixApp
                                                        [ PosAnn (Pn 244 7 117) ]
                                                        (InInfixApp
                                                           [ PosAnn (Pn 244 7 117) ]
                                                           (RefExpr
                                                              [ PosAnn (Pn 244 7 117) ]
                                                              (RName [ PosAnn (Pn 244 7 117) ] "n"))
                                                           "+"
                                                           (NumExpr
                                                              [ PosAnn (Pn 248 7 121) ] "1"))))
                                              ]))))
                                  (RelPred
                                     [ PosAnn (Pn 252 7 125) ]
                                     (InfixRel
                                        [ PosAnn (Pn 252 7 125) ]
                                        (InInfixRel
                                           [ PosAnn (Pn 252 7 125) ]
                                           (RefExpr
                                              [ PosAnn (Pn 252 7 125) ]
                                              (RName [ PosAnn (Pn 252 7 125) ] "m"))
                                           [ IP_E
                                               [ PosAnn (Pn 254 7 127) ]
                                               "="
                                               (RefExpr
                                                  [ PosAnn (Pn 256 7 129) ]
                                                  (RName [ PosAnn (Pn 256 7 129) ] "n"))
                                           ])))))
                            (ForallPred
                               [ PosAnn (Pn 258 7 131) ]
                               (SchemaTextDecl
                                  [ PosAnn (Pn 260 7 133) ]
                                  (DeclPart
                                     [ PosAnn (Pn 260 7 133) ]
                                     [ Declaration
                                         [ PosAnn (Pn 260 7 133) ]
                                         [ DName [ PosAnn (Pn 260 7 133) ] "n" ]
                                         (RefExpr
                                            [ PosAnn (Pn 264 7 137) ]
                                            (RName [ PosAnn (Pn 264 7 137) ] "\8469"))
                                     ]))
                               (NegPred
                                  [ PosAnn (Pn 268 7 141) ]
                                  (RelPred
                                     [ PosAnn (Pn 270 7 143) ]
                                     (InfixRel
                                        [ PosAnn (Pn 270 7 143) ]
                                        (InInfixRel
                                           [ PosAnn (Pn 270 7 143) ]
                                           (FuncApplExpr
                                              [ PosAnn (Pn 270 7 143) ]
                                              (InfixApp
                                                 [ PosAnn (Pn 270 7 143) ]
                                                 (InInfixApp
                                                    [ PosAnn (Pn 270 7 143) ]
                                                    (RefExpr
                                                       [ PosAnn (Pn 270 7 143) ]
                                                       (RName [ PosAnn (Pn 270 7 143) ] "n"))
                                                    "+"
                                                    (NumExpr [ PosAnn (Pn 274 7 147) ] "1"))))
                                           [ IP_E
                                               [ PosAnn (Pn 276 7 149) ]
                                               "="
                                               (NumExpr [ PosAnn (Pn 278 7 151) ] "0")
                                           ]))))))
                         (ForallPred
                            [ PosAnn (Pn 280 7 153) ]
                            (SchemaText
                               [ PosAnn (Pn 282 7 155) ]
                               (DeclPart
                                  [ PosAnn (Pn 282 7 155) ]
                                  [ Declaration
                                      [ PosAnn (Pn 282 7 155) ]
                                      [ DName [ PosAnn (Pn 282 7 155) ] "w" ]
                                      (PowerExpr
                                         [ PosAnn (Pn 286 7 159) ]
                                         (RefExpr
                                            [ PosAnn (Pn 288 7 161) ]
                                            (RName [ PosAnn (Pn 288 7 161) ] "\8469")))
                                  ])
                               (AndPred
                                  [ PosAnn (Pn 292 7 165) ]
                                  (RelPred
                                     [ PosAnn (Pn 292 7 165) ]
                                     (InfixRel
                                        [ PosAnn (Pn 292 7 165) ]
                                        (InInfixRel
                                           [ PosAnn (Pn 292 7 165) ]
                                           (NumExpr [ PosAnn (Pn 292 7 165) ] "0")
                                           [ IP_E
                                               [ PosAnn (Pn 294 7 167) ]
                                               "\8712"
                                               (RefExpr
                                                  [ PosAnn (Pn 296 7 169) ]
                                                  (RName [ PosAnn (Pn 296 7 169) ] "w"))
                                           ])))
                                  (ForallPred
                                     [ PosAnn (Pn 301 7 174) , ExprInParAnn ]
                                     (SchemaTextDecl
                                        [ PosAnn (Pn 303 7 176) ]
                                        (DeclPart
                                           [ PosAnn (Pn 303 7 176) ]
                                           [ Declaration
                                               [ PosAnn (Pn 303 7 176) ]
                                               [ DName [ PosAnn (Pn 303 7 176) ] "y" ]
                                               (RefExpr
                                                  [ PosAnn (Pn 307 7 180) ]
                                                  (RName [ PosAnn (Pn 307 7 180) ] "w"))
                                           ]))
                                     (RelPred
                                        [ PosAnn (Pn 311 7 184) ]
                                        (InfixRel
                                           [ PosAnn (Pn 311 7 184) ]
                                           (InInfixRel
                                              [ PosAnn (Pn 311 7 184) ]
                                              (FuncApplExpr
                                                 [ PosAnn (Pn 311 7 184) ]
                                                 (InfixApp
                                                    [ PosAnn (Pn 311 7 184) ]
                                                    (InInfixApp
                                                       [ PosAnn (Pn 311 7 184) ]
                                                       (RefExpr
                                                          [ PosAnn (Pn 311 7 184) ]
                                                          (RName [ PosAnn (Pn 311 7 184) ] "y"))
                                                       "+"
                                                       (NumExpr [ PosAnn (Pn 315 7 188) ] "1"))))
                                              [ IP_E
                                                  [ PosAnn (Pn 317 7 190) ]
                                                  "\8712"
                                                  (RefExpr
                                                     [ PosAnn (Pn 319 7 192) ]
                                                     (RName [ PosAnn (Pn 319 7 192) ] "w"))
                                              ]))))))
                            (RelPred
                               [ PosAnn (Pn 324 7 197) ]
                               (InfixRel
                                  [ PosAnn (Pn 324 7 197) ]
                                  (InInfixRel
                                     [ PosAnn (Pn 324 7 197) ]
                                     (RefExpr
                                        [ PosAnn (Pn 324 7 197) ]
                                        (RName [ PosAnn (Pn 324 7 197) ] "w"))
                                     [ IP_E
                                         [ PosAnn (Pn 326 7 199) ]
                                         "="
                                         (RefExpr
                                            [ PosAnn (Pn 328 7 201) ]
                                            (RName [ PosAnn (Pn 328 7 201) ] "\8469"))
                                     ])))))
                      (ForallPred
                         [ PosAnn (Pn 330 7 203) ]
                         (SchemaTextDecl
                            [ PosAnn (Pn 332 7 205) ]
                            (DeclPart
                               [ PosAnn (Pn 332 7 205) ]
                               [ Declaration
                                   [ PosAnn (Pn 332 7 205) ]
                                   [ DName [ PosAnn (Pn 332 7 205) ] "m" ]
                                   (RefExpr
                                      [ PosAnn (Pn 336 7 209) ]
                                      (RName [ PosAnn (Pn 336 7 209) ] "\8469"))
                               ]))
                         (RelPred
                            [ PosAnn (Pn 340 7 213) ]
                            (InfixRel
                               [ PosAnn (Pn 340 7 213) ]
                               (InInfixRel
                                  [ PosAnn (Pn 340 7 213) ]
                                  (FuncApplExpr
                                     [ PosAnn (Pn 340 7 213) ]
                                     (InfixApp
                                        [ PosAnn (Pn 340 7 213) ]
                                        (InInfixApp
                                           [ PosAnn (Pn 340 7 213) ]
                                           (RefExpr
                                              [ PosAnn (Pn 340 7 213) ]
                                              (RName [ PosAnn (Pn 340 7 213) ] "m"))
                                           "+"
                                           (NumExpr [ PosAnn (Pn 344 7 217) ] "0"))))
                                  [ IP_E
                                      [ PosAnn (Pn 346 7 219) ]
                                      "="
                                      (RefExpr
                                         [ PosAnn (Pn 348 7 221) ]
                                         (RName [ PosAnn (Pn 348 7 221) ] "m"))
                                  ])))))
                   (ForallPred
                      [ PosAnn (Pn 350 7 223) ]
                      (SchemaTextDecl
                         [ PosAnn (Pn 355 7 228) ]
                         (DeclPart
                            [ PosAnn (Pn 355 7 228) ]
                            [ Declaration
                                [ PosAnn (Pn 355 7 228) ]
                                [ DName [ PosAnn (Pn 352 7 225) ] "m"
                                , DName [ PosAnn (Pn 355 7 228) ] "n"
                                ]
                                (RefExpr
                                   [ PosAnn (Pn 359 7 232) ]
                                   (RName [ PosAnn (Pn 359 7 232) ] "\8469"))
                            ]))
                      (RelPred
                         [ PosAnn (Pn 363 7 236) ]
                         (InfixRel
                            [ PosAnn (Pn 363 7 236) ]
                            (InInfixRel
                               [ PosAnn (Pn 363 7 236) ]
                               (FuncApplExpr
                                  [ PosAnn (Pn 363 7 236) ]
                                  (InfixApp
                                     [ PosAnn (Pn 363 7 236) ]
                                     (InInfixApp
                                        [ PosAnn (Pn 363 7 236) ]
                                        (RefExpr
                                           [ PosAnn (Pn 363 7 236) ]
                                           (RName [ PosAnn (Pn 363 7 236) ] "m"))
                                        "+"
                                        (FuncApplExpr
                                           [ PosAnn (Pn 368 7 241) ]
                                           (InfixApp
                                              [ PosAnn (Pn 368 7 241) ]
                                              (InInfixApp
                                                 [ PosAnn (Pn 368 7 241) ]
                                                 (RefExpr
                                                    [ PosAnn (Pn 368 7 241) ]
                                                    (RName [ PosAnn (Pn 368 7 241) ] "n"))
                                                 "+"
                                                 (NumExpr [ PosAnn (Pn 372 7 245) ] "1")))))))
                               [ IP_E
                                   [ PosAnn (Pn 375 7 248) ]
                                   "="
                                   (FuncApplExpr
                                      [ PosAnn (Pn 378 7 251) ]
                                      (InfixApp
                                         [ PosAnn (Pn 378 7 251) ]
                                         (InInfixApp
                                            [ PosAnn (Pn 378 7 251) ]
                                            (FuncApplExpr
                                               [ PosAnn (Pn 378 7 251) ]
                                               (InfixApp
                                                  [ PosAnn (Pn 378 7 251) ]
                                                  (InInfixApp
                                                     [ PosAnn (Pn 378 7 251) ]
                                                     (RefExpr
                                                        [ PosAnn (Pn 378 7 251) ]
                                                        (RName [ PosAnn (Pn 378 7 251) ] "m"))
                                                     "+"
                                                     (RefExpr
                                                        [ PosAnn (Pn 382 7 255) ]
                                                        (RName [ PosAnn (Pn 382 7 255) ] "n")))))
                                            "+"
                                            (NumExpr [ PosAnn (Pn 387 7 260) ] "1"))))
                               ]))))))
             "\8233"
         ]
     ])


[Linearized tree (Step 2: )]

"─" section "prelude" " "
 generic ("ℙ" _)
 ["𝔸"]
 "╷" "ℕ" : ℙ "𝔸" " "
 "╷" "number_literal_0" : "ℕ" ;  "number_literal_1" : "ℕ" " "
 function "30" leftassoc (_ "+" _)
 "╷" _ "+" _ : ℙ (("𝔸" × "𝔸" )  × "𝔸" )  | ∀ "m", "n" : "ℕ" ∃↘1↖ "p" : (_ "+" _)"p" . "1" "=" ("m", "n")∧
 ∀ "m", "n" : "ℕ" ("m" "+" "n" )  "∈" "ℕ" ∧
 ∀ "m", "n" : "ℕ" | ("m" "+" "1" )  "=" ("n" "+" "1" )  "m" "=" "n" ∧
 ∀ "n" : "ℕ" ¬ ("n" "+" "1" )  "=" "0" ∧
 ∀ "w" : ℙ "ℕ" | "0" "∈" "w" ∧
 ∀ "y" : "w" ("y" "+" "1" )  "∈" "w" "w" "=" "ℕ" ∧
 ∀ "m" : "ℕ" ("m" "+" "0" )  "=" "m" ∧
 ∀ "m", "n" : "ℕ" ("m" "+" ("n" "+" "1" )  )  "=" (("m" "+" "n" )  "+" "1" )  " "
```

##### <a name="latex_o_syn_3">Parse specificaitons in Latex and output stage 3
```
$ ParseISOZ res/specs/ISOZ/toolkits/prelude.tex -s 0x10

[Syntactically Transformed tree (Step 3: )]


SpecSectA
  [ SchNameMapAnn (fromList [])
  , OpMapAnn
      (fromList
         [ ( "+" , "function:30:leftassoc" )
         , ( "\215" , "generic:8:leftassoc" )
         , ( "\8473" , "generic::" )
         ])
  , PosAnn (Pn 0 1 1)
  ]
  [ InheritingSectionA
      [ PosAnn (Pn 0 1 1) ]
      "prelude"
      []
      [ OperatorPara
          [ PosAnn (Pn 20 2 3) ]
          (GenericTemplate
             [ PosAnn (Pn 20 2 3) ]
             (PrefixCatTemplate
                [ PosAnn (Pn 28 2 11) ]
                (PrefixTemplate
                   [ PosAnn (Pn 28 2 11) ]
                   (PrePrefixName [ PosAnn (Pn 29 2 12) ] "\8473"))))
      , GivenParaA [ PosAnn (Pn 36 3 2) ] [ "\120120" ]
      , AxdefParaA
          [ PosAnn (Pn 41 4 1) ]
          (SchemaConsExpr
             [ PosAnn (Pn 42 4 2) ]
             (VarConsExpr
                [ PosAnn (Pn 42 4 2) ]
                "\8469"
                (PowerExpr
                   [ PosAnn (Pn 46 4 6) ]
                   (RefExprA [ PosAnn (Pn 48 4 8) ] "\120120")))
             (TruePred [ PosAnn (Pn 42 4 2) ]))
      , AxdefParaA
          [ PosAnn (Pn 51 5 1) ]
          (SchemaConsExpr
             [ PosAnn (Pn 52 5 2) ]
             (AndExpr
                [ PosAnn (Pn 52 5 2) ]
                (VarConsExpr
                   [ PosAnn (Pn 52 5 2) ]
                   "number_literal_0"
                   (RefExprA [ PosAnn (Pn 71 5 21) ] "\8469"))
                (VarConsExpr
                   [ PosAnn (Pn 73 5 23) ]
                   "number_literal_1"
                   (RefExprA [ PosAnn (Pn 92 5 42) ] "\8469")))
             (TruePred [ PosAnn (Pn 52 5 2) ]))
      , OperatorPara
          [ PosAnn (Pn 97 6 3) ]
          (FunctionTemplate
             [ PosAnn (Pn 97 6 3) ]
             (InfixCatTemplate
                [ PosAnn (Pn 106 6 12) ]
                (Prec [ PosAnn (Pn 106 6 12) ] "30")
                (LeftAssoc [ PosAnn (Pn 109 6 15) ])
                (InfixTemplate
                   [ PosAnn (Pn 119 6 25) ]
                   (InInfixName [ PosAnn (Pn 120 6 26) ] "+"))))
      , AxdefParaA
          [ PosAnn (Pn 128 7 1) ]
          (SchemaConsExpr
             [ PosAnn (Pn 129 7 2) ]
             (VarConsExpr
                [ PosAnn (Pn 129 7 2) ]
                "\8904+\8904"
                (PowerExpr
                   [ PosAnn (Pn 137 7 10) ]
                   (SetCompExprA
                      [ PosAnn (Pn 141 7 14) , ParserParDepthAnn 1 ]
                      (SchemaConsExpr
                         [ PosAnn (Pn 141 7 14) , ParserParDepthAnn 1 ]
                         (AndExpr
                            [ PosAnn (Pn 141 7 14) , ParserParDepthAnn 1 ]
                            (VarConsExpr
                               [ PosAnn (Pn 141 7 14) , ParserParDepthAnn 1 ]
                               "i0"
                               (SetCompExprA
                                  [ PosAnn (Pn 141 7 14) , ParserParDepthAnn 0 ]
                                  (SchemaConsExpr
                                     [ PosAnn (Pn 141 7 14) , ParserParDepthAnn 0 ]
                                     (AndExpr
                                        [ PosAnn (Pn 141 7 14) , ParserParDepthAnn 0 ]
                                        (VarConsExpr
                                           [ PosAnn (Pn 141 7 14) , ParserParDepthAnn 0 ]
                                           "i0"
                                           (RefExprA [ PosAnn (Pn 141 7 14) ] "\120120"))
                                        (VarConsExpr
                                           [ PosAnn (Pn 141 7 14) , ParserParDepthAnn 0 ]
                                           "i1"
                                           (RefExprA [ PosAnn (Pn 145 7 18) ] "\120120")))
                                     (TruePred [ PosAnn (Pn 141 7 14) , ParserParDepthAnn 0 ]))
                                  (TupleExtExpr
                                     [ PosAnn (Pn 141 7 14) , ParserParDepthAnn 0 ]
                                     (RefExprA [ PosAnn (Pn 141 7 14) , ParserParDepthAnn 0 ] "i0")
                                     [ RefExprA [ PosAnn (Pn 141 7 14) , ParserParDepthAnn 0 ] "i1"
                                     ])))
                            (VarConsExpr
                               [ PosAnn (Pn 141 7 14) , ParserParDepthAnn 1 ]
                               "i1"
                               (RefExprA [ PosAnn (Pn 150 7 23) ] "\120120")))
                         (TruePred [ PosAnn (Pn 141 7 14) , ParserParDepthAnn 1 ]))
                      (TupleExtExpr
                         [ PosAnn (Pn 141 7 14) , ParserParDepthAnn 1 ]
                         (RefExprA [ PosAnn (Pn 141 7 14) , ParserParDepthAnn 1 ] "i0")
                         [ RefExprA [ PosAnn (Pn 141 7 14) , ParserParDepthAnn 1 ] "i1"
                         ]))))
             (AndPred
                [ PosAnn (Pn 155 7 28) ]
                (AndPred
                   [ PosAnn (Pn 155 7 28) ]
                   (AndPred
                      [ PosAnn (Pn 155 7 28) ]
                      (AndPred
                         [ PosAnn (Pn 155 7 28) ]
                         (AndPred
                            [ PosAnn (Pn 155 7 28) ]
                            (AndPred
                               [ PosAnn (Pn 155 7 28) ]
                               (ForallPredA
                                  [ PosAnn (Pn 155 7 28) ]
                                  (SchemaConsExpr
                                     [ PosAnn (Pn 160 7 33) ]
                                     (AndExpr
                                        [ PosAnn (Pn 157 7 30) ]
                                        (VarConsExpr
                                           [ PosAnn (Pn 157 7 30) ]
                                           "m"
                                           (RefExprA [ PosAnn (Pn 164 7 37) ] "\8469"))
                                        (VarConsExpr
                                           [ PosAnn (Pn 160 7 33) ]
                                           "n"
                                           (RefExprA [ PosAnn (Pn 164 7 37) ] "\8469")))
                                     (TruePred [ PosAnn (Pn 160 7 33) ]))
                                  (Exists1PredA
                                     [ PosAnn (Pn 168 7 41) ]
                                     (SchemaConsExpr
                                        [ PosAnn (Pn 173 7 46) ]
                                        (VarConsExpr
                                           [ PosAnn (Pn 173 7 46) ]
                                           "p"
                                           (RefExprA [ PosAnn (Pn 177 7 50) ] "\8904+\8904"))
                                        (TruePred [ PosAnn (Pn 173 7 46) ]))
                                     (MemPred
                                        [ PosAnn (Pn 187 7 60) ]
                                        (TupleSelExpr
                                           [ PosAnn (Pn 187 7 60) ]
                                           (RefExprA [ PosAnn (Pn 187 7 60) ] "p")
                                           "1")
                                        (SetExpr
                                           [ PosAnn (Pn 191 7 64) ]
                                           [ TupleExtExpr
                                               [ PosAnn (Pn 193 7 66) ]
                                               (RefExprA [ PosAnn (Pn 194 7 67) ] "m")
                                               [ RefExprA [ PosAnn (Pn 197 7 70) ] "n" ]
                                           ]))))
                               (ForallPredA
                                  [ PosAnn (Pn 200 7 73) ]
                                  (SchemaConsExpr
                                     [ PosAnn (Pn 205 7 78) ]
                                     (AndExpr
                                        [ PosAnn (Pn 202 7 75) ]
                                        (VarConsExpr
                                           [ PosAnn (Pn 202 7 75) ]
                                           "m"
                                           (RefExprA [ PosAnn (Pn 209 7 82) ] "\8469"))
                                        (VarConsExpr
                                           [ PosAnn (Pn 205 7 78) ]
                                           "n"
                                           (RefExprA [ PosAnn (Pn 209 7 82) ] "\8469")))
                                     (TruePred [ PosAnn (Pn 205 7 78) ]))
                                  (MemPred
                                     [ PosAnn (Pn 213 7 86) ]
                                     (FuncApplExpr
                                        [ PosAnn (Pn 213 7 86) ]
                                        (InfixApp
                                           [ PosAnn (Pn 213 7 86) ]
                                           (InInfixApp
                                              [ PosAnn (Pn 213 7 86) ]
                                              (RefExprA [ PosAnn (Pn 213 7 86) ] "m")
                                              "+"
                                              (RefExprA [ PosAnn (Pn 217 7 90) ] "n"))))
                                     (RefExprA [ PosAnn (Pn 221 7 94) ] "\8469"))))
                            (ForallPredA
                               [ PosAnn (Pn 223 7 96) ]
                               (SchemaConsExpr
                                  [ PosAnn (Pn 228 7 101) ]
                                  (AndExpr
                                     [ PosAnn (Pn 225 7 98) ]
                                     (VarConsExpr
                                        [ PosAnn (Pn 225 7 98) ]
                                        "m"
                                        (RefExprA [ PosAnn (Pn 232 7 105) ] "\8469"))
                                     (VarConsExpr
                                        [ PosAnn (Pn 228 7 101) ]
                                        "n"
                                        (RefExprA [ PosAnn (Pn 232 7 105) ] "\8469")))
                                  (MemPred
                                     [ PosAnn (Pn 236 7 109) ]
                                     (FuncApplExpr
                                        [ PosAnn (Pn 236 7 109) ]
                                        (InfixApp
                                           [ PosAnn (Pn 236 7 109) ]
                                           (InInfixApp
                                              [ PosAnn (Pn 236 7 109) ]
                                              (RefExprA [ PosAnn (Pn 236 7 109) ] "m")
                                              "+"
                                              (NumExpr [ PosAnn (Pn 240 7 113) ] "1"))))
                                     (SetExpr
                                        [ PosAnn (Pn 242 7 115) ]
                                        [ FuncApplExpr
                                            [ PosAnn (Pn 244 7 117) ]
                                            (InfixApp
                                               [ PosAnn (Pn 244 7 117) ]
                                               (InInfixApp
                                                  [ PosAnn (Pn 244 7 117) ]
                                                  (RefExprA [ PosAnn (Pn 244 7 117) ] "n")
                                                  "+"
                                                  (NumExpr [ PosAnn (Pn 248 7 121) ] "1")))
                                        ])))
                               (MemPred
                                  [ PosAnn (Pn 252 7 125) ]
                                  (RefExprA [ PosAnn (Pn 252 7 125) ] "m")
                                  (SetExpr
                                     [ PosAnn (Pn 254 7 127) ]
                                     [ RefExprA [ PosAnn (Pn 256 7 129) ] "n" ]))))
                         (ForallPredA
                            [ PosAnn (Pn 258 7 131) ]
                            (SchemaConsExpr
                               [ PosAnn (Pn 260 7 133) ]
                               (VarConsExpr
                                  [ PosAnn (Pn 260 7 133) ]
                                  "n"
                                  (RefExprA [ PosAnn (Pn 264 7 137) ] "\8469"))
                               (TruePred [ PosAnn (Pn 260 7 133) ]))
                            (NegPred
                               [ PosAnn (Pn 268 7 141) ]
                               (MemPred
                                  [ PosAnn (Pn 270 7 143) ]
                                  (FuncApplExpr
                                     [ PosAnn (Pn 270 7 143) ]
                                     (InfixApp
                                        [ PosAnn (Pn 270 7 143) ]
                                        (InInfixApp
                                           [ PosAnn (Pn 270 7 143) ]
                                           (RefExprA [ PosAnn (Pn 270 7 143) ] "n")
                                           "+"
                                           (NumExpr [ PosAnn (Pn 274 7 147) ] "1"))))
                                  (SetExpr
                                     [ PosAnn (Pn 276 7 149) ]
                                     [ NumExpr [ PosAnn (Pn 278 7 151) ] "0" ])))))
                      (ForallPredA
                         [ PosAnn (Pn 280 7 153) ]
                         (SchemaConsExpr
                            [ PosAnn (Pn 282 7 155) ]
                            (VarConsExpr
                               [ PosAnn (Pn 282 7 155) ]
                               "w"
                               (PowerExpr
                                  [ PosAnn (Pn 286 7 159) ]
                                  (RefExprA [ PosAnn (Pn 288 7 161) ] "\8469")))
                            (AndPred
                               [ PosAnn (Pn 292 7 165) ]
                               (MemPred
                                  [ PosAnn (Pn 292 7 165) ]
                                  (NumExpr [ PosAnn (Pn 292 7 165) ] "0")
                                  (RefExprA [ PosAnn (Pn 296 7 169) ] "w"))
                               (ForallPredA
                                  [ PosAnn (Pn 301 7 174) , ExprInParAnn ]
                                  (SchemaConsExpr
                                     [ PosAnn (Pn 303 7 176) ]
                                     (VarConsExpr
                                        [ PosAnn (Pn 303 7 176) ]
                                        "y"
                                        (RefExprA [ PosAnn (Pn 307 7 180) ] "w"))
                                     (TruePred [ PosAnn (Pn 303 7 176) ]))
                                  (MemPred
                                     [ PosAnn (Pn 311 7 184) ]
                                     (FuncApplExpr
                                        [ PosAnn (Pn 311 7 184) ]
                                        (InfixApp
                                           [ PosAnn (Pn 311 7 184) ]
                                           (InInfixApp
                                              [ PosAnn (Pn 311 7 184) ]
                                              (RefExprA [ PosAnn (Pn 311 7 184) ] "y")
                                              "+"
                                              (NumExpr [ PosAnn (Pn 315 7 188) ] "1"))))
                                     (RefExprA [ PosAnn (Pn 319 7 192) ] "w")))))
                         (MemPred
                            [ PosAnn (Pn 324 7 197) ]
                            (RefExprA [ PosAnn (Pn 324 7 197) ] "w")
                            (SetExpr
                               [ PosAnn (Pn 326 7 199) ]
                               [ RefExprA [ PosAnn (Pn 328 7 201) ] "\8469" ]))))
                   (ForallPredA
                      [ PosAnn (Pn 330 7 203) ]
                      (SchemaConsExpr
                         [ PosAnn (Pn 332 7 205) ]
                         (VarConsExpr
                            [ PosAnn (Pn 332 7 205) ]
                            "m"
                            (RefExprA [ PosAnn (Pn 336 7 209) ] "\8469"))
                         (TruePred [ PosAnn (Pn 332 7 205) ]))
                      (MemPred
                         [ PosAnn (Pn 340 7 213) ]
                         (FuncApplExpr
                            [ PosAnn (Pn 340 7 213) ]
                            (InfixApp
                               [ PosAnn (Pn 340 7 213) ]
                               (InInfixApp
                                  [ PosAnn (Pn 340 7 213) ]
                                  (RefExprA [ PosAnn (Pn 340 7 213) ] "m")
                                  "+"
                                  (NumExpr [ PosAnn (Pn 344 7 217) ] "0"))))
                         (SetExpr
                            [ PosAnn (Pn 346 7 219) ]
                            [ RefExprA [ PosAnn (Pn 348 7 221) ] "m" ]))))
                (ForallPredA
                   [ PosAnn (Pn 350 7 223) ]
                   (SchemaConsExpr
                      [ PosAnn (Pn 355 7 228) ]
                      (AndExpr
                         [ PosAnn (Pn 352 7 225) ]
                         (VarConsExpr
                            [ PosAnn (Pn 352 7 225) ]
                            "m"
                            (RefExprA [ PosAnn (Pn 359 7 232) ] "\8469"))
                         (VarConsExpr
                            [ PosAnn (Pn 355 7 228) ]
                            "n"
                            (RefExprA [ PosAnn (Pn 359 7 232) ] "\8469")))
                      (TruePred [ PosAnn (Pn 355 7 228) ]))
                   (MemPred
                      [ PosAnn (Pn 363 7 236) ]
                      (FuncApplExpr
                         [ PosAnn (Pn 363 7 236) ]
                         (InfixApp
                            [ PosAnn (Pn 363 7 236) ]
                            (InInfixApp
                               [ PosAnn (Pn 363 7 236) ]
                               (RefExprA [ PosAnn (Pn 363 7 236) ] "m")
                               "+"
                               (FuncApplExpr
                                  [ PosAnn (Pn 368 7 241) ]
                                  (InfixApp
                                     [ PosAnn (Pn 368 7 241) ]
                                     (InInfixApp
                                        [ PosAnn (Pn 368 7 241) ]
                                        (RefExprA [ PosAnn (Pn 368 7 241) ] "n")
                                        "+"
                                        (NumExpr [ PosAnn (Pn 372 7 245) ] "1")))))))
                      (SetExpr
                         [ PosAnn (Pn 375 7 248) ]
                         [ FuncApplExpr
                             [ PosAnn (Pn 378 7 251) ]
                             (InfixApp
                                [ PosAnn (Pn 378 7 251) ]
                                (InInfixApp
                                   [ PosAnn (Pn 378 7 251) ]
                                   (FuncApplExpr
                                      [ PosAnn (Pn 378 7 251) ]
                                      (InfixApp
                                         [ PosAnn (Pn 378 7 251) ]
                                         (InInfixApp
                                            [ PosAnn (Pn 378 7 251) ]
                                            (RefExprA [ PosAnn (Pn 378 7 251) ] "m")
                                            "+"
                                            (RefExprA [ PosAnn (Pn 382 7 255) ] "n"))))
                                   "+"
                                   (NumExpr [ PosAnn (Pn 387 7 260) ] "1")))
                         ])))))
      ]
  ]
```

##### <a name="latex_o_syn_4">Parse specificaitons in Latex and output stage 4
```
$ ParseISOZ res/specs/ISOZ/toolkits/prelude.tex -s 0x20

[Syntactically Transformed tree (Step 4: Type Checked)]


SpecSectA
  [ SchNameMapAnn (fromList [])
  , OpMapAnn
      (fromList
         [ ( "+" , "function:30:leftassoc" )
         , ( "\215" , "generic:8:leftassoc" )
         , ( "\8473" , "generic::" )
         ])
  , PosAnn (Pn 0 1 1)
  ]
  [ InheritingSectionA
      [ SectTypeEnvAnn
          (SectTypeEnv
             (fromList
                [ ( "number_literal_0" , ( "prelude" , Type (GIVEN "\120120") ) )
                , ( "number_literal_1" , ( "prelude" , Type (GIVEN "\120120") ) )
                , ( "\8469" , ( "prelude" , Type (PowerType (GIVEN "\120120")) ) )
                , ( "\8904+\8904"
                  , ( "prelude"
                    , Type
                        (PowerType
                           (ProdType
                              [ ProdType [ GIVEN "\120120" , GIVEN "\120120" ]
                              , GIVEN "\120120"
                              ]))
                    )
                  )
                , ( "\120120"
                  , ( "prelude" , Type (PowerType (GIVEN "\120120")) )
                  )
                ]))
      , PosAnn (Pn 0 1 1)
      ]
      "prelude"
      []
      [ GivenParaA
          [ SigAnn
              (fromList [ ( "\120120" , Type (PowerType (GIVEN "\120120")) ) ])
          , PosAnn (Pn 36 3 2)
          ]
          [ "\120120" ]
      , AxdefParaA
          [ SigAnn
              (fromList [ ( "\8469" , Type (PowerType (GIVEN "\120120")) ) ])
          , PosAnn (Pn 41 4 1)
          ]
          (SchemaConsExpr
             [ TypeAnn
                 (Type
                    (PowerType
                       (SchType
                          (fromList [ ( "\8469" , Type (PowerType (GIVEN "\120120")) ) ]))))
             , PosAnn (Pn 42 4 2)
             ]
             (VarConsExpr
                [ TypeAnn
                    (Type
                       (PowerType
                          (SchType
                             (fromList [ ( "\8469" , Type (PowerType (GIVEN "\120120")) ) ]))))
                , PosAnn (Pn 42 4 2)
                ]
                "\8469"
                (PowerExpr
                   [ PosAnn (Pn 46 4 6)
                   , TypeAnn (Type (PowerType (PowerType (GIVEN "\120120"))))
                   ]
                   (RefExprA
                      [ TypeAnn (Type (PowerType (GIVEN "\120120")))
                      , PosAnn (Pn 48 4 8)
                      ]
                      "\120120")))
             (TruePred [ PosAnn (Pn 42 4 2) ]))
      , AxdefParaA
          [ SigAnn
              (fromList
                 [ ( "number_literal_0" , Type (GIVEN "\120120") )
                 , ( "number_literal_1" , Type (GIVEN "\120120") )
                 ])
          , PosAnn (Pn 51 5 1)
          ]
          (SchemaConsExpr
             [ TypeAnn
                 (Type
                    (PowerType
                       (SchType
                          (fromList
                             [ ( "number_literal_0" , Type (GIVEN "\120120") )
                             , ( "number_literal_1" , Type (GIVEN "\120120") )
                             ]))))
             , PosAnn (Pn 52 5 2)
             ]
             (AndExpr
                [ TypeAnn
                    (Type
                       (PowerType
                          (SchType
                             (fromList
                                [ ( "number_literal_0" , Type (GIVEN "\120120") )
                                , ( "number_literal_1" , Type (GIVEN "\120120") )
                                ]))))
                , PosAnn (Pn 52 5 2)
                ]
                (VarConsExpr
                   [ TypeAnn
                       (Type
                          (PowerType
                             (SchType
                                (fromList [ ( "number_literal_0" , Type (GIVEN "\120120") ) ]))))
                   , PosAnn (Pn 52 5 2)
                   ]
                   "number_literal_0"
                   (RefExprA
                      [ TypeAnn (Type (PowerType (GIVEN "\120120")))
                      , PosAnn (Pn 71 5 21)
                      ]
                      "\8469"))
                (VarConsExpr
                   [ TypeAnn
                       (Type
                          (PowerType
                             (SchType
                                (fromList [ ( "number_literal_1" , Type (GIVEN "\120120") ) ]))))
                   , PosAnn (Pn 73 5 23)
                   ]
                   "number_literal_1"
                   (RefExprA
                      [ TypeAnn (Type (PowerType (GIVEN "\120120")))
                      , PosAnn (Pn 92 5 42)
                      ]
                      "\8469")))
             (TruePred [ PosAnn (Pn 52 5 2) ]))
      , AxdefParaA
          [ SigAnn
              (fromList
                 [ ( "\8904+\8904"
                   , Type
                       (PowerType
                          (ProdType
                             [ ProdType [ GIVEN "\120120" , GIVEN "\120120" ]
                             , GIVEN "\120120"
                             ]))
                   )
                 ])
          , PosAnn (Pn 128 7 1)
          ]
          (SchemaConsExpr
             [ TypeAnn
                 (Type
                    (PowerType
                       (SchType
                          (fromList
                             [ ( "\8904+\8904"
                               , Type
                                   (PowerType
                                      (ProdType
                                         [ ProdType [ GIVEN "\120120" , GIVEN "\120120" ]
                                         , GIVEN "\120120"
                                         ]))
                               )
                             ]))))
             , PosAnn (Pn 129 7 2)
             ]
             (VarConsExpr
                [ TypeAnn
                    (Type
                       (PowerType
                          (SchType
                             (fromList
                                [ ( "\8904+\8904"
                                  , Type
                                      (PowerType
                                         (ProdType
                                            [ ProdType [ GIVEN "\120120" , GIVEN "\120120" ]
                                            , GIVEN "\120120"
                                            ]))
                                  )
                                ]))))
                , PosAnn (Pn 129 7 2)
                ]
                "\8904+\8904"
                (PowerExpr
                   [ PosAnn (Pn 137 7 10)
                   , TypeAnn
                       (Type
                          (PowerType
                             (PowerType
                                (ProdType
                                   [ ProdType [ GIVEN "\120120" , GIVEN "\120120" ]
                                   , GIVEN "\120120"
                                   ]))))
                   ]
                   (SetCompExprA
                      [ TypeAnn
                          (Type
                             (PowerType
                                (ProdType
                                   [ ProdType [ GIVEN "\120120" , GIVEN "\120120" ]
                                   , GIVEN "\120120"
                                   ])))
                      , PosAnn (Pn 141 7 14)
                      , ParserParDepthAnn 1
                      ]
                      (SchemaConsExpr
                         [ TypeAnn
                             (Type
                                (PowerType
                                   (SchType
                                      (fromList
                                         [ ( "i0"
                                           , Type (ProdType [ GIVEN "\120120" , GIVEN "\120120" ])
                                           )
                                         , ( "i1" , Type (GIVEN "\120120") )
                                         ]))))
                         , PosAnn (Pn 141 7 14)
                         , ParserParDepthAnn 1
                         ]
                         (AndExpr
                            [ TypeAnn
                                (Type
                                   (PowerType
                                      (SchType
                                         (fromList
                                            [ ( "i0"
                                              , Type
                                                  (ProdType [ GIVEN "\120120" , GIVEN "\120120" ])
                                              )
                                            , ( "i1" , Type (GIVEN "\120120") )
                                            ]))))
                            , PosAnn (Pn 141 7 14)
                            , ParserParDepthAnn 1
                            ]
                            (VarConsExpr
                               [ TypeAnn
                                   (Type
                                      (PowerType
                                         (SchType
                                            (fromList
                                               [ ( "i0"
                                                 , Type
                                                     (ProdType
                                                        [ GIVEN "\120120" , GIVEN "\120120" ])
                                                 )
                                               ]))))
                               , PosAnn (Pn 141 7 14)
                               , ParserParDepthAnn 1
                               ]
                               "i0"
                               (SetCompExprA
                                  [ TypeAnn
                                      (Type
                                         (PowerType
                                            (ProdType [ GIVEN "\120120" , GIVEN "\120120" ])))
                                  , PosAnn (Pn 141 7 14)
                                  , ParserParDepthAnn 0
                                  ]
                                  (SchemaConsExpr
                                     [ TypeAnn
                                         (Type
                                            (PowerType
                                               (SchType
                                                  (fromList
                                                     [ ( "i0" , Type (GIVEN "\120120") )
                                                     , ( "i1" , Type (GIVEN "\120120") )
                                                     ]))))
                                     , PosAnn (Pn 141 7 14)
                                     , ParserParDepthAnn 0
                                     ]
                                     (AndExpr
                                        [ TypeAnn
                                            (Type
                                               (PowerType
                                                  (SchType
                                                     (fromList
                                                        [ ( "i0" , Type (GIVEN "\120120") )
                                                        , ( "i1" , Type (GIVEN "\120120") )
                                                        ]))))
                                        , PosAnn (Pn 141 7 14)
                                        , ParserParDepthAnn 0
                                        ]
                                        (VarConsExpr
                                           [ TypeAnn
                                               (Type
                                                  (PowerType
                                                     (SchType
                                                        (fromList
                                                           [ ( "i0" , Type (GIVEN "\120120") ) ]))))
                                           , PosAnn (Pn 141 7 14)
                                           , ParserParDepthAnn 0
                                           ]
                                           "i0"
                                           (RefExprA
                                              [ TypeAnn (Type (PowerType (GIVEN "\120120")))
                                              , PosAnn (Pn 141 7 14)
                                              ]
                                              "\120120"))
                                        (VarConsExpr
                                           [ TypeAnn
                                               (Type
                                                  (PowerType
                                                     (SchType
                                                        (fromList
                                                           [ ( "i1" , Type (GIVEN "\120120") ) ]))))
                                           , PosAnn (Pn 141 7 14)
                                           , ParserParDepthAnn 0
                                           ]
                                           "i1"
                                           (RefExprA
                                              [ TypeAnn (Type (PowerType (GIVEN "\120120")))
                                              , PosAnn (Pn 145 7 18)
                                              ]
                                              "\120120")))
                                     (TruePred [ PosAnn (Pn 141 7 14) , ParserParDepthAnn 0 ]))
                                  (TupleExtExpr
                                     [ PosAnn (Pn 141 7 14)
                                     , ParserParDepthAnn 0
                                     , TypeAnn
                                         (Type (ProdType [ GIVEN "\120120" , GIVEN "\120120" ]))
                                     ]
                                     (RefExprA
                                        [ TypeAnn (Type (GIVEN "\120120"))
                                        , PosAnn (Pn 141 7 14)
                                        , ParserParDepthAnn 0
                                        ]
                                        "i0")
                                     [ RefExprA
                                         [ TypeAnn (Type (GIVEN "\120120"))
                                         , PosAnn (Pn 141 7 14)
                                         , ParserParDepthAnn 0
                                         ]
                                         "i1"
                                     ])))
                            (VarConsExpr
                               [ TypeAnn
                                   (Type
                                      (PowerType
                                         (SchType
                                            (fromList [ ( "i1" , Type (GIVEN "\120120") ) ]))))
                               , PosAnn (Pn 141 7 14)
                               , ParserParDepthAnn 1
                               ]
                               "i1"
                               (RefExprA
                                  [ TypeAnn (Type (PowerType (GIVEN "\120120")))
                                  , PosAnn (Pn 150 7 23)
                                  ]
                                  "\120120")))
                         (TruePred [ PosAnn (Pn 141 7 14) , ParserParDepthAnn 1 ]))
                      (TupleExtExpr
                         [ PosAnn (Pn 141 7 14)
                         , ParserParDepthAnn 1
                         , TypeAnn
                             (Type
                                (ProdType
                                   [ ProdType [ GIVEN "\120120" , GIVEN "\120120" ]
                                   , GIVEN "\120120"
                                   ]))
                         ]
                         (RefExprA
                            [ TypeAnn (Type (ProdType [ GIVEN "\120120" , GIVEN "\120120" ]))
                            , PosAnn (Pn 141 7 14)
                            , ParserParDepthAnn 1
                            ]
                            "i0")
                         [ RefExprA
                             [ TypeAnn (Type (GIVEN "\120120"))
                             , PosAnn (Pn 141 7 14)
                             , ParserParDepthAnn 1
                             ]
                             "i1"
                         ]))))
             (AndPred
                [ PosAnn (Pn 155 7 28) ]
                (AndPred
                   [ PosAnn (Pn 155 7 28) ]
                   (AndPred
                      [ PosAnn (Pn 155 7 28) ]
                      (AndPred
                         [ PosAnn (Pn 155 7 28) ]
                         (AndPred
                            [ PosAnn (Pn 155 7 28) ]
                            (AndPred
                               [ PosAnn (Pn 155 7 28) ]
                               (ForallPredA
                                  [ PosAnn (Pn 155 7 28) ]
                                  (SchemaConsExpr
                                     [ TypeAnn
                                         (Type
                                            (PowerType
                                               (SchType
                                                  (fromList
                                                     [ ( "m" , Type (GIVEN "\120120") )
                                                     , ( "n" , Type (GIVEN "\120120") )
                                                     ]))))
                                     , PosAnn (Pn 160 7 33)
                                     ]
                                     (AndExpr
                                        [ TypeAnn
                                            (Type
                                               (PowerType
                                                  (SchType
                                                     (fromList
                                                        [ ( "m" , Type (GIVEN "\120120") )
                                                        , ( "n" , Type (GIVEN "\120120") )
                                                        ]))))
                                        , PosAnn (Pn 157 7 30)
                                        ]
                                        (VarConsExpr
                                           [ TypeAnn
                                               (Type
                                                  (PowerType
                                                     (SchType
                                                        (fromList
                                                           [ ( "m" , Type (GIVEN "\120120") ) ]))))
                                           , PosAnn (Pn 157 7 30)
                                           ]
                                           "m"
                                           (RefExprA
                                              [ TypeAnn (Type (PowerType (GIVEN "\120120")))
                                              , PosAnn (Pn 164 7 37)
                                              ]
                                              "\8469"))
                                        (VarConsExpr
                                           [ TypeAnn
                                               (Type
                                                  (PowerType
                                                     (SchType
                                                        (fromList
                                                           [ ( "n" , Type (GIVEN "\120120") ) ]))))
                                           , PosAnn (Pn 160 7 33)
                                           ]
                                           "n"
                                           (RefExprA
                                              [ TypeAnn (Type (PowerType (GIVEN "\120120")))
                                              , PosAnn (Pn 164 7 37)
                                              ]
                                              "\8469")))
                                     (TruePred [ PosAnn (Pn 160 7 33) ]))
                                  (Exists1PredA
                                     [ PosAnn (Pn 168 7 41) ]
                                     (SchemaConsExpr
                                        [ TypeAnn
                                            (Type
                                               (PowerType
                                                  (SchType
                                                     (fromList
                                                        [ ( "p"
                                                          , Type
                                                              (ProdType
                                                                 [ ProdType
                                                                     [ GIVEN "\120120"
                                                                     , GIVEN "\120120"
                                                                     ]
                                                                 , GIVEN "\120120"
                                                                 ])
                                                          )
                                                        ]))))
                                        , PosAnn (Pn 173 7 46)
                                        ]
                                        (VarConsExpr
                                           [ TypeAnn
                                               (Type
                                                  (PowerType
                                                     (SchType
                                                        (fromList
                                                           [ ( "p"
                                                             , Type
                                                                 (ProdType
                                                                    [ ProdType
                                                                        [ GIVEN "\120120"
                                                                        , GIVEN "\120120"
                                                                        ]
                                                                    , GIVEN "\120120"
                                                                    ])
                                                             )
                                                           ]))))
                                           , PosAnn (Pn 173 7 46)
                                           ]
                                           "p"
                                           (RefExprA
                                              [ TypeAnn
                                                  (Type
                                                     (PowerType
                                                        (ProdType
                                                           [ ProdType
                                                               [ GIVEN "\120120" , GIVEN "\120120" ]
                                                           , GIVEN "\120120"
                                                           ])))
                                              , PosAnn (Pn 177 7 50)
                                              ]
                                              "\8904+\8904"))
                                        (TruePred [ PosAnn (Pn 173 7 46) ]))
                                     (MemPred
                                        [ PosAnn (Pn 187 7 60) ]
                                        (TupleSelExpr
                                           [ TypeAnn
                                               (Type
                                                  (ProdType [ GIVEN "\120120" , GIVEN "\120120" ]))
                                           , PosAnn (Pn 187 7 60)
                                           ]
                                           (RefExprA
                                              [ TypeAnn
                                                  (Type
                                                     (ProdType
                                                        [ ProdType
                                                            [ GIVEN "\120120" , GIVEN "\120120" ]
                                                        , GIVEN "\120120"
                                                        ]))
                                              , PosAnn (Pn 187 7 60)
                                              ]
                                              "p")
                                           "1")
                                        (SetExpr
                                           [ TypeAnn
                                               (Type
                                                  (PowerType
                                                     (ProdType
                                                        [ GIVEN "\120120" , GIVEN "\120120" ])))
                                           , PosAnn (Pn 191 7 64)
                                           ]
                                           [ TupleExtExpr
                                               [ PosAnn (Pn 193 7 66)
                                               , TypeAnn
                                                   (Type
                                                      (ProdType
                                                         [ GIVEN "\120120" , GIVEN "\120120" ]))
                                               ]
                                               (RefExprA
                                                  [ TypeAnn (Type (GIVEN "\120120"))
                                                  , PosAnn (Pn 194 7 67)
                                                  ]
                                                  "m")
                                               [ RefExprA
                                                   [ TypeAnn (Type (GIVEN "\120120"))
                                                   , PosAnn (Pn 197 7 70)
                                                   ]
                                                   "n"
                                               ]
                                           ]))))
                               (ForallPredA
                                  [ PosAnn (Pn 200 7 73) ]
                                  (SchemaConsExpr
                                     [ TypeAnn
                                         (Type
                                            (PowerType
                                               (SchType
                                                  (fromList
                                                     [ ( "m" , Type (GIVEN "\120120") )
                                                     , ( "n" , Type (GIVEN "\120120") )
                                                     ]))))
                                     , PosAnn (Pn 205 7 78)
                                     ]
                                     (AndExpr
                                        [ TypeAnn
                                            (Type
                                               (PowerType
                                                  (SchType
                                                     (fromList
                                                        [ ( "m" , Type (GIVEN "\120120") )
                                                        , ( "n" , Type (GIVEN "\120120") )
                                                        ]))))
                                        , PosAnn (Pn 202 7 75)
                                        ]
                                        (VarConsExpr
                                           [ TypeAnn
                                               (Type
                                                  (PowerType
                                                     (SchType
                                                        (fromList
                                                           [ ( "m" , Type (GIVEN "\120120") ) ]))))
                                           , PosAnn (Pn 202 7 75)
                                           ]
                                           "m"
                                           (RefExprA
                                              [ TypeAnn (Type (PowerType (GIVEN "\120120")))
                                              , PosAnn (Pn 209 7 82)
                                              ]
                                              "\8469"))
                                        (VarConsExpr
                                           [ TypeAnn
                                               (Type
                                                  (PowerType
                                                     (SchType
                                                        (fromList
                                                           [ ( "n" , Type (GIVEN "\120120") ) ]))))
                                           , PosAnn (Pn 205 7 78)
                                           ]
                                           "n"
                                           (RefExprA
                                              [ TypeAnn (Type (PowerType (GIVEN "\120120")))
                                              , PosAnn (Pn 209 7 82)
                                              ]
                                              "\8469")))
                                     (TruePred [ PosAnn (Pn 205 7 78) ]))
                                  (MemPred
                                     [ PosAnn (Pn 213 7 86) ]
                                     (ApplExpr
                                        [ TypeAnn (Type (GIVEN "\120120")) , PosAnn (Pn 213 7 86) ]
                                        (RefExprA
                                           [ TypeAnn
                                               (Type
                                                  (PowerType
                                                     (ProdType
                                                        [ ProdType
                                                            [ GIVEN "\120120" , GIVEN "\120120" ]
                                                        , GIVEN "\120120"
                                                        ])))
                                           , PosAnn (Pn 213 7 86)
                                           ]
                                           "\8904+\8904")
                                        (TupleExtExpr
                                           [ PosAnn (Pn 213 7 86)
                                           , TypeAnn
                                               (Type
                                                  (ProdType [ GIVEN "\120120" , GIVEN "\120120" ]))
                                           ]
                                           (RefExprA
                                              [ TypeAnn (Type (GIVEN "\120120"))
                                              , PosAnn (Pn 213 7 86)
                                              ]
                                              "m")
                                           [ RefExprA
                                               [ TypeAnn (Type (GIVEN "\120120"))
                                               , PosAnn (Pn 217 7 90)
                                               ]
                                               "n"
                                           ]))
                                     (RefExprA
                                        [ TypeAnn (Type (PowerType (GIVEN "\120120")))
                                        , PosAnn (Pn 221 7 94)
                                        ]
                                        "\8469"))))
                            (ForallPredA
                               [ PosAnn (Pn 223 7 96) ]
                               (SchemaConsExpr
                                  [ TypeAnn
                                      (Type
                                         (PowerType
                                            (SchType
                                               (fromList
                                                  [ ( "m" , Type (GIVEN "\120120") )
                                                  , ( "n" , Type (GIVEN "\120120") )
                                                  ]))))
                                  , PosAnn (Pn 228 7 101)
                                  ]
                                  (AndExpr
                                     [ TypeAnn
                                         (Type
                                            (PowerType
                                               (SchType
                                                  (fromList
                                                     [ ( "m" , Type (GIVEN "\120120") )
                                                     , ( "n" , Type (GIVEN "\120120") )
                                                     ]))))
                                     , PosAnn (Pn 225 7 98)
                                     ]
                                     (VarConsExpr
                                        [ TypeAnn
                                            (Type
                                               (PowerType
                                                  (SchType
                                                     (fromList
                                                        [ ( "m" , Type (GIVEN "\120120") ) ]))))
                                        , PosAnn (Pn 225 7 98)
                                        ]
                                        "m"
                                        (RefExprA
                                           [ TypeAnn (Type (PowerType (GIVEN "\120120")))
                                           , PosAnn (Pn 232 7 105)
                                           ]
                                           "\8469"))
                                     (VarConsExpr
                                        [ TypeAnn
                                            (Type
                                               (PowerType
                                                  (SchType
                                                     (fromList
                                                        [ ( "n" , Type (GIVEN "\120120") ) ]))))
                                        , PosAnn (Pn 228 7 101)
                                        ]
                                        "n"
                                        (RefExprA
                                           [ TypeAnn (Type (PowerType (GIVEN "\120120")))
                                           , PosAnn (Pn 232 7 105)
                                           ]
                                           "\8469")))
                                  (MemPred
                                     [ PosAnn (Pn 236 7 109) ]
                                     (ApplExpr
                                        [ TypeAnn (Type (GIVEN "\120120")) , PosAnn (Pn 236 7 109) ]
                                        (RefExprA
                                           [ TypeAnn
                                               (Type
                                                  (PowerType
                                                     (ProdType
                                                        [ ProdType
                                                            [ GIVEN "\120120" , GIVEN "\120120" ]
                                                        , GIVEN "\120120"
                                                        ])))
                                           , PosAnn (Pn 236 7 109)
                                           ]
                                           "\8904+\8904")
                                        (TupleExtExpr
                                           [ PosAnn (Pn 236 7 109)
                                           , TypeAnn
                                               (Type
                                                  (ProdType [ GIVEN "\120120" , GIVEN "\120120" ]))
                                           ]
                                           (RefExprA
                                              [ TypeAnn (Type (GIVEN "\120120"))
                                              , PosAnn (Pn 236 7 109)
                                              ]
                                              "m")
                                           [ NumExpr
                                               [ TypeAnn (Type (GIVEN "\120120"))
                                               , PosAnn (Pn 240 7 113)
                                               ]
                                               "1"
                                           ]))
                                     (SetExpr
                                        [ TypeAnn (Type (PowerType (GIVEN "\120120")))
                                        , PosAnn (Pn 242 7 115)
                                        ]
                                        [ ApplExpr
                                            [ TypeAnn (Type (GIVEN "\120120"))
                                            , PosAnn (Pn 244 7 117)
                                            ]
                                            (RefExprA
                                               [ TypeAnn
                                                   (Type
                                                      (PowerType
                                                         (ProdType
                                                            [ ProdType
                                                                [ GIVEN "\120120"
                                                                , GIVEN "\120120"
                                                                ]
                                                            , GIVEN "\120120"
                                                            ])))
                                               , PosAnn (Pn 244 7 117)
                                               ]
                                               "\8904+\8904")
                                            (TupleExtExpr
                                               [ PosAnn (Pn 244 7 117)
                                               , TypeAnn
                                                   (Type
                                                      (ProdType
                                                         [ GIVEN "\120120" , GIVEN "\120120" ]))
                                               ]
                                               (RefExprA
                                                  [ TypeAnn (Type (GIVEN "\120120"))
                                                  , PosAnn (Pn 244 7 117)
                                                  ]
                                                  "n")
                                               [ NumExpr
                                                   [ TypeAnn (Type (GIVEN "\120120"))
                                                   , PosAnn (Pn 248 7 121)
                                                   ]
                                                   "1"
                                               ])
                                        ])))
                               (MemPred
                                  [ PosAnn (Pn 252 7 125) ]
                                  (RefExprA
                                     [ TypeAnn (Type (GIVEN "\120120")) , PosAnn (Pn 252 7 125) ]
                                     "m")
                                  (SetExpr
                                     [ TypeAnn (Type (PowerType (GIVEN "\120120")))
                                     , PosAnn (Pn 254 7 127)
                                     ]
                                     [ RefExprA
                                         [ TypeAnn (Type (GIVEN "\120120"))
                                         , PosAnn (Pn 256 7 129)
                                         ]
                                         "n"
                                     ]))))
                         (ForallPredA
                            [ PosAnn (Pn 258 7 131) ]
                            (SchemaConsExpr
                               [ TypeAnn
                                   (Type
                                      (PowerType
                                         (SchType (fromList [ ( "n" , Type (GIVEN "\120120") ) ]))))
                               , PosAnn (Pn 260 7 133)
                               ]
                               (VarConsExpr
                                  [ TypeAnn
                                      (Type
                                         (PowerType
                                            (SchType
                                               (fromList [ ( "n" , Type (GIVEN "\120120") ) ]))))
                                  , PosAnn (Pn 260 7 133)
                                  ]
                                  "n"
                                  (RefExprA
                                     [ TypeAnn (Type (PowerType (GIVEN "\120120")))
                                     , PosAnn (Pn 264 7 137)
                                     ]
                                     "\8469"))
                               (TruePred [ PosAnn (Pn 260 7 133) ]))
                            (NegPred
                               [ PosAnn (Pn 268 7 141) ]
                               (MemPred
                                  [ PosAnn (Pn 270 7 143) ]
                                  (ApplExpr
                                     [ TypeAnn (Type (GIVEN "\120120")) , PosAnn (Pn 270 7 143) ]
                                     (RefExprA
                                        [ TypeAnn
                                            (Type
                                               (PowerType
                                                  (ProdType
                                                     [ ProdType
                                                         [ GIVEN "\120120" , GIVEN "\120120" ]
                                                     , GIVEN "\120120"
                                                     ])))
                                        , PosAnn (Pn 270 7 143)
                                        ]
                                        "\8904+\8904")
                                     (TupleExtExpr
                                        [ PosAnn (Pn 270 7 143)
                                        , TypeAnn
                                            (Type (ProdType [ GIVEN "\120120" , GIVEN "\120120" ]))
                                        ]
                                        (RefExprA
                                           [ TypeAnn (Type (GIVEN "\120120"))
                                           , PosAnn (Pn 270 7 143)
                                           ]
                                           "n")
                                        [ NumExpr
                                            [ TypeAnn (Type (GIVEN "\120120"))
                                            , PosAnn (Pn 274 7 147)
                                            ]
                                            "1"
                                        ]))
                                  (SetExpr
                                     [ TypeAnn (Type (PowerType (GIVEN "\120120")))
                                     , PosAnn (Pn 276 7 149)
                                     ]
                                     [ NumExpr
                                         [ TypeAnn (Type (GIVEN "\120120"))
                                         , PosAnn (Pn 278 7 151)
                                         ]
                                         "0"
                                     ])))))
                      (ForallPredA
                         [ PosAnn (Pn 280 7 153) ]
                         (SchemaConsExpr
                            [ TypeAnn
                                (Type
                                   (PowerType
                                      (SchType
                                         (fromList
                                            [ ( "w" , Type (PowerType (GIVEN "\120120")) ) ]))))
                            , PosAnn (Pn 282 7 155)
                            ]
                            (VarConsExpr
                               [ TypeAnn
                                   (Type
                                      (PowerType
                                         (SchType
                                            (fromList
                                               [ ( "w" , Type (PowerType (GIVEN "\120120")) ) ]))))
                               , PosAnn (Pn 282 7 155)
                               ]
                               "w"
                               (PowerExpr
                                  [ PosAnn (Pn 286 7 159)
                                  , TypeAnn (Type (PowerType (PowerType (GIVEN "\120120"))))
                                  ]
                                  (RefExprA
                                     [ TypeAnn (Type (PowerType (GIVEN "\120120")))
                                     , PosAnn (Pn 288 7 161)
                                     ]
                                     "\8469")))
                            (AndPred
                               [ PosAnn (Pn 292 7 165) ]
                               (MemPred
                                  [ PosAnn (Pn 292 7 165) ]
                                  (NumExpr
                                     [ TypeAnn (Type (GIVEN "\120120")) , PosAnn (Pn 292 7 165) ]
                                     "0")
                                  (RefExprA
                                     [ TypeAnn (Type (PowerType (GIVEN "\120120")))
                                     , PosAnn (Pn 296 7 169)
                                     ]
                                     "w"))
                               (ForallPredA
                                  [ PosAnn (Pn 301 7 174) , ExprInParAnn ]
                                  (SchemaConsExpr
                                     [ TypeAnn
                                         (Type
                                            (PowerType
                                               (SchType
                                                  (fromList [ ( "y" , Type (GIVEN "\120120") ) ]))))
                                     , PosAnn (Pn 303 7 176)
                                     ]
                                     (VarConsExpr
                                        [ TypeAnn
                                            (Type
                                               (PowerType
                                                  (SchType
                                                     (fromList
                                                        [ ( "y" , Type (GIVEN "\120120") ) ]))))
                                        , PosAnn (Pn 303 7 176)
                                        ]
                                        "y"
                                        (RefExprA
                                           [ TypeAnn (Type (PowerType (GIVEN "\120120")))
                                           , PosAnn (Pn 307 7 180)
                                           ]
                                           "w"))
                                     (TruePred [ PosAnn (Pn 303 7 176) ]))
                                  (MemPred
                                     [ PosAnn (Pn 311 7 184) ]
                                     (ApplExpr
                                        [ TypeAnn (Type (GIVEN "\120120")) , PosAnn (Pn 311 7 184) ]
                                        (RefExprA
                                           [ TypeAnn
                                               (Type
                                                  (PowerType
                                                     (ProdType
                                                        [ ProdType
                                                            [ GIVEN "\120120" , GIVEN "\120120" ]
                                                        , GIVEN "\120120"
                                                        ])))
                                           , PosAnn (Pn 311 7 184)
                                           ]
                                           "\8904+\8904")
                                        (TupleExtExpr
                                           [ PosAnn (Pn 311 7 184)
                                           , TypeAnn
                                               (Type
                                                  (ProdType [ GIVEN "\120120" , GIVEN "\120120" ]))
                                           ]
                                           (RefExprA
                                              [ TypeAnn (Type (GIVEN "\120120"))
                                              , PosAnn (Pn 311 7 184)
                                              ]
                                              "y")
                                           [ NumExpr
                                               [ TypeAnn (Type (GIVEN "\120120"))
                                               , PosAnn (Pn 315 7 188)
                                               ]
                                               "1"
                                           ]))
                                     (RefExprA
                                        [ TypeAnn (Type (PowerType (GIVEN "\120120")))
                                        , PosAnn (Pn 319 7 192)
                                        ]
                                        "w")))))
                         (MemPred
                            [ PosAnn (Pn 324 7 197) ]
                            (RefExprA
                               [ TypeAnn (Type (PowerType (GIVEN "\120120")))
                               , PosAnn (Pn 324 7 197)
                               ]
                               "w")
                            (SetExpr
                               [ TypeAnn (Type (PowerType (PowerType (GIVEN "\120120"))))
                               , PosAnn (Pn 326 7 199)
                               ]
                               [ RefExprA
                                   [ TypeAnn (Type (PowerType (GIVEN "\120120")))
                                   , PosAnn (Pn 328 7 201)
                                   ]
                                   "\8469"
                               ]))))
                   (ForallPredA
                      [ PosAnn (Pn 330 7 203) ]
                      (SchemaConsExpr
                         [ TypeAnn
                             (Type
                                (PowerType
                                   (SchType (fromList [ ( "m" , Type (GIVEN "\120120") ) ]))))
                         , PosAnn (Pn 332 7 205)
                         ]
                         (VarConsExpr
                            [ TypeAnn
                                (Type
                                   (PowerType
                                      (SchType (fromList [ ( "m" , Type (GIVEN "\120120") ) ]))))
                            , PosAnn (Pn 332 7 205)
                            ]
                            "m"
                            (RefExprA
                               [ TypeAnn (Type (PowerType (GIVEN "\120120")))
                               , PosAnn (Pn 336 7 209)
                               ]
                               "\8469"))
                         (TruePred [ PosAnn (Pn 332 7 205) ]))
                      (MemPred
                         [ PosAnn (Pn 340 7 213) ]
                         (ApplExpr
                            [ TypeAnn (Type (GIVEN "\120120")) , PosAnn (Pn 340 7 213) ]
                            (RefExprA
                               [ TypeAnn
                                   (Type
                                      (PowerType
                                         (ProdType
                                            [ ProdType [ GIVEN "\120120" , GIVEN "\120120" ]
                                            , GIVEN "\120120"
                                            ])))
                               , PosAnn (Pn 340 7 213)
                               ]
                               "\8904+\8904")
                            (TupleExtExpr
                               [ PosAnn (Pn 340 7 213)
                               , TypeAnn (Type (ProdType [ GIVEN "\120120" , GIVEN "\120120" ]))
                               ]
                               (RefExprA
                                  [ TypeAnn (Type (GIVEN "\120120")) , PosAnn (Pn 340 7 213) ] "m")
                               [ NumExpr
                                   [ TypeAnn (Type (GIVEN "\120120")) , PosAnn (Pn 344 7 217) ] "0"
                               ]))
                         (SetExpr
                            [ TypeAnn (Type (PowerType (GIVEN "\120120")))
                            , PosAnn (Pn 346 7 219)
                            ]
                            [ RefExprA
                                [ TypeAnn (Type (GIVEN "\120120")) , PosAnn (Pn 348 7 221) ] "m"
                            ]))))
                (ForallPredA
                   [ PosAnn (Pn 350 7 223) ]
                   (SchemaConsExpr
                      [ TypeAnn
                          (Type
                             (PowerType
                                (SchType
                                   (fromList
                                      [ ( "m" , Type (GIVEN "\120120") )
                                      , ( "n" , Type (GIVEN "\120120") )
                                      ]))))
                      , PosAnn (Pn 355 7 228)
                      ]
                      (AndExpr
                         [ TypeAnn
                             (Type
                                (PowerType
                                   (SchType
                                      (fromList
                                         [ ( "m" , Type (GIVEN "\120120") )
                                         , ( "n" , Type (GIVEN "\120120") )
                                         ]))))
                         , PosAnn (Pn 352 7 225)
                         ]
                         (VarConsExpr
                            [ TypeAnn
                                (Type
                                   (PowerType
                                      (SchType (fromList [ ( "m" , Type (GIVEN "\120120") ) ]))))
                            , PosAnn (Pn 352 7 225)
                            ]
                            "m"
                            (RefExprA
                               [ TypeAnn (Type (PowerType (GIVEN "\120120")))
                               , PosAnn (Pn 359 7 232)
                               ]
                               "\8469"))
                         (VarConsExpr
                            [ TypeAnn
                                (Type
                                   (PowerType
                                      (SchType (fromList [ ( "n" , Type (GIVEN "\120120") ) ]))))
                            , PosAnn (Pn 355 7 228)
                            ]
                            "n"
                            (RefExprA
                               [ TypeAnn (Type (PowerType (GIVEN "\120120")))
                               , PosAnn (Pn 359 7 232)
                               ]
                               "\8469")))
                      (TruePred [ PosAnn (Pn 355 7 228) ]))
                   (MemPred
                      [ PosAnn (Pn 363 7 236) ]
                      (ApplExpr
                         [ TypeAnn (Type (GIVEN "\120120")) , PosAnn (Pn 363 7 236) ]
                         (RefExprA
                            [ TypeAnn
                                (Type
                                   (PowerType
                                      (ProdType
                                         [ ProdType [ GIVEN "\120120" , GIVEN "\120120" ]
                                         , GIVEN "\120120"
                                         ])))
                            , PosAnn (Pn 363 7 236)
                            ]
                            "\8904+\8904")
                         (TupleExtExpr
                            [ PosAnn (Pn 363 7 236)
                            , TypeAnn (Type (ProdType [ GIVEN "\120120" , GIVEN "\120120" ]))
                            ]
                            (RefExprA
                               [ TypeAnn (Type (GIVEN "\120120")) , PosAnn (Pn 363 7 236) ] "m")
                            [ ApplExpr
                                [ TypeAnn (Type (GIVEN "\120120")) , PosAnn (Pn 368 7 241) ]
                                (RefExprA
                                   [ TypeAnn
                                       (Type
                                          (PowerType
                                             (ProdType
                                                [ ProdType [ GIVEN "\120120" , GIVEN "\120120" ]
                                                , GIVEN "\120120"
                                                ])))
                                   , PosAnn (Pn 368 7 241)
                                   ]
                                   "\8904+\8904")
                                (TupleExtExpr
                                   [ PosAnn (Pn 368 7 241)
                                   , TypeAnn (Type (ProdType [ GIVEN "\120120" , GIVEN "\120120" ]))
                                   ]
                                   (RefExprA
                                      [ TypeAnn (Type (GIVEN "\120120")) , PosAnn (Pn 368 7 241) ]
                                      "n")
                                   [ NumExpr
                                       [ TypeAnn (Type (GIVEN "\120120")) , PosAnn (Pn 372 7 245) ]
                                       "1"
                                   ])
                            ]))
                      (SetExpr
                         [ TypeAnn (Type (PowerType (GIVEN "\120120")))
                         , PosAnn (Pn 375 7 248)
                         ]
                         [ ApplExpr
                             [ TypeAnn (Type (GIVEN "\120120")) , PosAnn (Pn 378 7 251) ]
                             (RefExprA
                                [ TypeAnn
                                    (Type
                                       (PowerType
                                          (ProdType
                                             [ ProdType [ GIVEN "\120120" , GIVEN "\120120" ]
                                             , GIVEN "\120120"
                                             ])))
                                , PosAnn (Pn 378 7 251)
                                ]
                                "\8904+\8904")
                             (TupleExtExpr
                                [ PosAnn (Pn 378 7 251)
                                , TypeAnn (Type (ProdType [ GIVEN "\120120" , GIVEN "\120120" ]))
                                ]
                                (ApplExpr
                                   [ TypeAnn (Type (GIVEN "\120120")) , PosAnn (Pn 378 7 251) ]
                                   (RefExprA
                                      [ TypeAnn
                                          (Type
                                             (PowerType
                                                (ProdType
                                                   [ ProdType [ GIVEN "\120120" , GIVEN "\120120" ]
                                                   , GIVEN "\120120"
                                                   ])))
                                      , PosAnn (Pn 378 7 251)
                                      ]
                                      "\8904+\8904")
                                   (TupleExtExpr
                                      [ PosAnn (Pn 378 7 251)
                                      , TypeAnn
                                          (Type (ProdType [ GIVEN "\120120" , GIVEN "\120120" ]))
                                      ]
                                      (RefExprA
                                         [ TypeAnn (Type (GIVEN "\120120"))
                                         , PosAnn (Pn 378 7 251)
                                         ]
                                         "m")
                                      [ RefExprA
                                          [ TypeAnn (Type (GIVEN "\120120"))
                                          , PosAnn (Pn 382 7 255)
                                          ]
                                          "n"
                                      ]))
                                [ NumExpr
                                    [ TypeAnn (Type (GIVEN "\120120")) , PosAnn (Pn 387 7 260) ] "1"
                                ])
                         ])))))
      ]
  ]

[ParseCircus] Parse and typecheck successfully.
```
