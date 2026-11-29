# 同梱している他者の著作物

このリポジトリの [MIT License](LICENSE)（Copyright (c) 2026 Hide369）が及ぶのは、Hide369 が作成した部分だけである。次の表のファイルは他者の著作物で、MIT License の対象外である。それぞれ元の権利者のライセンスに従う。

## 一覧

| パス | 内容 | 権利者・取得元 | ライセンス |
|---|---|---|---|
| `.agents/skills/` | Superpowers のスキル（日本語に訳したもの） | Jesse Vincent（[obra/superpowers](https://github.com/obra/superpowers)） | MIT（[全文](#superpowers)） |
| `docs_source/csharp/` | C# のドキュメント | Microsoft（[dotnet/docs](https://github.com/dotnet/docs)） | 文書は [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)、コードは [MIT](https://github.com/dotnet/docs/blob/main/LICENSE-CODE) |
| `docs_source/csharp-spec.md`・`docs/pg_data/csharp-language-specification-unified.md` | C# 言語仕様 | dotnet/csharpstandard の貢献者（[dotnet/csharpstandard](https://github.com/dotnet/csharpstandard)） | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| `docs_source/go/`・`docs_source/go-spec.md`・`docs/pg_data/go-language-specification.md` | Go のドキュメントと言語仕様 | The Go Authors（[golang/website](https://github.com/golang/website)） | BSD-3-Clause（[全文](#go)） |
| `docs_source/python-spec.md`・`docs/pg_data/python-language-reference-unified.md` | Python 言語リファレンス | Python Software Foundation（[python/cpython](https://github.com/python/cpython) の `Doc/`） | [PSF License Version 2 と Zero-Clause BSD の二重ライセンス](https://docs.python.org/3/license.html) |
| `docs_source/typescript.md`・`docs/pg_data/typescript-documentation-unified.md` | TypeScript のドキュメント | Microsoft（[microsoft/TypeScript-Website](https://github.com/microsoft/TypeScript-Website)） | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| `docs_source/mermaid/` | Mermaid のドキュメント | Knut Sveidqvist ほか（[mermaid-js/mermaid](https://github.com/mermaid-js/mermaid)） | MIT（[全文](#mermaid)） |
| `docs_source/markdown/` | GitHub の Markdown の書き方のドキュメント | GitHub（[github/docs](https://github.com/github/docs)） | 文書は [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)、コードは [MIT](https://github.com/github/docs/blob/main/LICENSE-CODE) |
| `docs_source/streamlit.md` | Streamlit のドキュメント（`llms-full.txt`） | Streamlit の貢献者（[streamlit/docs](https://github.com/streamlit/docs)） | [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0) |
| `docs_source/langchain-text-splitters.md` | LangChain のドキュメント（`llms-full.txt`） | LangChain（[langchain-ai/docs](https://github.com/langchain-ai/docs)） | MIT（[全文](#langchain)） |
| `docs_source/ollama.md` | Ollama のドキュメント（`llms-full.txt`） | Ollama（[ollama/ollama](https://github.com/ollama/ollama)） | MIT（[全文](#ollama)） |
| `docs_source/huggingface_hub.md` | huggingface_hub のドキュメント（`llms-full.txt`） | Hugging Face（[huggingface/huggingface_hub](https://github.com/huggingface/huggingface_hub)） | [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0) |
| `docs_source/pymupdf.md` | PyMuPDF のドキュメント（`llms-full.txt`） | Artifex Software, Inc.（[pymupdf/PyMuPDF](https://github.com/pymupdf/PyMuPDF)） | [GNU AGPL v3.0](https://www.gnu.org/licenses/agpl-3.0.html) |
| `docs_source/mcp.md` | Model Context Protocol のドキュメント（`llms-full.txt`） | MCP の貢献者（[modelcontextprotocol/modelcontextprotocol](https://github.com/modelcontextprotocol/modelcontextprotocol)） | 文書は CC BY 4.0、仕様は Apache License 2.0（MIT からの移行中。[元のライセンス](https://github.com/modelcontextprotocol/modelcontextprotocol/blob/main/LICENSE)） |
| `rag_web/static/vendor/marked-*.min.js` | marked（Markdown の表示） | MarkedJS・Christopher Jeffrey（[markedjs/marked](https://github.com/markedjs/marked)） | MIT（ファイルの先頭に表示あり） |
| `rag_web/static/vendor/mermaid-*.min.js` | Mermaid（図の表示） | Knut Sveidqvist ほか（[mermaid-js/mermaid](https://github.com/mermaid-js/mermaid)） | MIT（同じフォルダの `mermaid-*.LICENSE.txt`） |
| `rag_web/static/vendor/purify-*.min.js` | DOMPurify（HTMLの無害化） | Cure53 ほか（[cure53/DOMPurify](https://github.com/cure53/DOMPurify)） | [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0) と [Mozilla Public License 2.0](https://www.mozilla.org/MPL/2.0/) の二重ライセンス（ファイルの先頭に表示あり） |
| `docs/modify/` | セミナーのスライドの画像 | 各資料の権利者 | MIT の対象外。権利は元の資料の権利者にある |

`docs_source/` と `docs/pg_data/` は、検索（RAG）の材料として各取得元から取り込み、Markdown に変換・統合したものである（変換の際に、構成やリンクを変えている場合がある）。取得の手順は `docs_sources.toml` と `scripts/fetch_docs.py` にある。

## ライセンスの全文（MIT・BSD）

MIT License と BSD-3-Clause は、写しに著作権の表示とライセンスの文を含めることを条件にしている。そのため、ここに全文を置く。

### Superpowers

```
MIT License

Copyright (c) 2025 Jesse Vincent

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

### Mermaid

```
The MIT License (MIT)

Copyright (c) 2014 - 2022 Knut Sveidqvist

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

### LangChain

```
MIT License

Copyright (c) 2025 LangChain

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

### Ollama

```
MIT License

Copyright (c) Ollama

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

### Go

```
Copyright 2009 The Go Authors.

Redistribution and use in source and binary forms, with or without
modification, are permitted provided that the following conditions are
met:

   * Redistributions of source code must retain the above copyright
notice, this list of conditions and the following disclaimer.
   * Redistributions in binary form must reproduce the above
copyright notice, this list of conditions and the following disclaimer
in the documentation and/or other materials provided with the
distribution.
   * Neither the name of Google LLC nor the names of its
contributors may be used to endorse or promote products derived from
this software without specific prior written permission.

THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS
"AS IS" AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT
LIMITED TO, THE IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR
A PARTICULAR PURPOSE ARE DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT
OWNER OR CONTRIBUTORS BE LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL,
SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT
LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES; LOSS OF USE,
DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED AND ON ANY
THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT
(INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE
OF THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.
```
