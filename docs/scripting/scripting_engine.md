# 使用脚本引擎编写高级脚本（Advanced scripts using script engines）

`ScriptEngine` 是实现脚本语言的后端，也可用于编写需要使用脚本高级内部机制的脚本。例如，一个希望在评分时使用词频的脚本。

插件文档提供了关于如何编写插件以便 Elasticsearch 正确加载它的更多信息。要注册 `ScriptEngine`，插件应实现 `ScriptPlugin` 接口并覆盖 `getScriptEngine(Settings settings)` 方法。

下例展示一个自定义 `ScriptEngine`，使用语言名 `expert_scripts`。它实现了一个名为 `pure_df` 的脚本，可用作搜索脚本，用给定词条的文档频率覆盖每个文档的评分：

```java
private static class MyExpertScriptEngine implements ScriptEngine {
    @Override
    public String getType() {
        return "expert_scripts";
    }

    @Override
    public <T> T compile(String scriptName, String scriptSource, ScriptContext<T> context, Map<String, String> params) {
        if (context.equals(ScoreScript.CONTEXT) == false) {
            throw new IllegalArgumentException(getType() + " scripts cannot be used for context [" + context.name + "]");
        }
        // 我们用脚本 "source" 作为脚本标识符
        if ("pure_df".equals(scriptSource)) {
            ScoreScript.Factory factory = new PureDfFactory();
            return context.factoryClazz.cast(factory);
        }
        throw new IllegalArgumentException("Unknown script name " + scriptSource);
    }

    @Override
    public void close() {
        // 可选：关闭资源
    }

    @Override
    public Set<ScriptContext<?>> getSupportedContexts() {
        return Set.of(ScoreScript.CONTEXT);
    }

    private static class PureDfFactory implements ScoreScript.Factory, ScriptFactory {
        @Override
        public boolean isResultDeterministic() {
            // PureDfLeafFactory 只使用确定性 API，这意味着结果可缓存。
            return true;
        }

        @Override
        public LeafFactory newFactory(Map<String, Object> params, SearchLookup lookup) {
            return new PureDfLeafFactory(params, lookup);
        }
    }

    private static class PureDfLeafFactory implements LeafFactory {
        private final Map<String, Object> params;
        private final SearchLookup lookup;
        private final String field;
        private final String term;

        private PureDfLeafFactory(Map<String, Object> params, SearchLookup lookup) {
            if (params.containsKey("field") == false) {
                throw new IllegalArgumentException("Missing parameter [field]");
            }
            if (params.containsKey("term") == false) {
                throw new IllegalArgumentException("Missing parameter [term]");
            }
            this.params = params;
            this.lookup = lookup;
            field = params.get("field").toString();
            term = params.get("term").toString();
        }

        @Override
        public boolean needs_score() {
            return false; // 如果脚本需要评分则返回 true
        }

        @Override
        public boolean needs_termStats() {
            return false; // 如果脚本需要通过 get_termStats() 获取词条统计则返回 true
        }

        @Override
        public ScoreScript newInstance(DocReader docReader) throws IOException {
            DocValuesDocReader dvReader = (DocValuesDocReader) docReader;
            PostingsEnum postings = dvReader.getLeafReaderContext().reader().postings(new Term(field, term));
            if (postings == null) {
                /* 该字段和/或词条在此段中不存在，因此始终返回 0 */
                return new ScoreScript(params, lookup, docReader) {
                    @Override
                    public double execute(ExplanationHolder explanation) {
                        if (explanation != null) {
                            explanation.set("An example optional custom description to explain details for this script's execution; we'll provide a default one if you leave this out.");
                        }
                        return 0.0d;
                    }
                };
            }
            return new ScoreScript(params, lookup, docReader) {
                int currentDocid = -1;

                @Override
                public void setDocument(int docid) {
                    /* 如果 docid 小于等于当前 docid，advance 的行为未定义 */
                    if (postings.docID() < docid) {
                        try {
                            postings.advance(docid);
                        } catch (IOException e) {
                            throw new UncheckedIOException(e);
                        }
                    }
                    currentDocid = docid;
                }

                @Override
                public double execute(ExplanationHolder explanation) {
                    if (explanation != null) {
                        explanation.set("An example optional custom description to explain details for this script's execution; we'll provide a default one if you leave this out.");
                    }
                    if (postings.docID() != currentDocid) {
                        /* advance 越过了当前文档，因此该文档不含该词条 */
                        return 0.0d;
                    }
                    try {
                        return postings.freq();
                    } catch (IOException e) {
                        throw new UncheckedIOException(e);
                    }
                }
            };
        }
    }
}
```

可以通过把 `lang` 指定为 `expert_scripts`、并把脚本名作为脚本 source 来执行该脚本：

```http
POST /_search
{
  "query": {
    "function_score": {
      "query": {
        "match": {
          "body": "foo"
        }
      },
      "functions": [
        {
          "script_score": {
            "script": {
              "source": "pure_df",
              "lang": "expert_scripts",
              "params": {
                "field": "body",
                "term": "foo"
              }
            }
          }
        }
      ]
    }
  }
}
```

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/modules-scripting-engine.html)
