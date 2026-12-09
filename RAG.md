# RAG

이것이 RAG다! 개념정리

```python
async def ask(question: str, k: int = TOP_K):
    # ① 검색 — 질문과 가까운 조항 k개
    docs = store.similarity_search(question, k=k)
    # ② 조립 — 찾은 조항을 STEP 02의 grounded.md에 넣는다
    regulations = "\n\n".join(d.page_content for d in docs)
    system = load_prompt("grounded", system=SYSTEM_PROMPT, regulations=regulations)
    messages = [{"role": "system", "content": system}, {"role": "user", "content": question}]
    # ③ 답변 — STEP 02와 같은 generate_answer
    answer, usage = await generate_answer(messages)
    return docs, answer, usage


question = input("질문: ") or "출장비 정산은 언제까지 해야 해?"
print("사용한 질문:", question)
docs, answer, usage = asyncio.run(ask(question))
print("검색된 조항:", [d.metadata["article"] for d in docs])
print("답변:", answer.answer)
print("근거:", answer.sources, "/ 토큰:", usage)
```

```bash
> uv run python -m step03.rag_by_hand
질문: usb 집에 가져가도 되나?
사용한 질문: usb 집에 가져가도 되나?
검색된 조항: ['제53조', '제58조', '제18조', '제40조']
답변: USB 메모리 등 이동식 저장장치는 사용할 수 없습니다. 업무상 꼭 필요한 경우에는 보안팀에서 암호화 USB를 빌려 사용하고, 사용 후 7일 이내에 반납해야 합니다. (제53조) 더 궁금한 점이 있으면 말씀해 주세요.
근거: ['제53조'] / 토큰: {'input': 1231, 'output': 94}
```

검색된 조항 4개(top_k=4)로 가져온 ```docs```를 모두 regulation이라는 ```str```로 합쳐서 ```SYSTEM_PROMPT``` 와 함께 LLM에 보낸다.

그러면 LLM이 시스템 프롬프트의 명령대로 top_k의 4개를 참조하여 답변을 한다.

## top_k 중 잘못된 조항이 있다면?

전체문서를 가져오기 비용이 들어서 문서의 필요한 영역만 잘라서 잘라진 문서를 불러오는 개념

시스템 프롬프트에 명확한 목적이 있다면 LLM이 알아서 top_k 중 필요한 조항을 참조해 답변을 출력한다.
 