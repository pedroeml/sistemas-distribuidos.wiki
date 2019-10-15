**1.** Considerando o comportamento de eventual lider election  (veja o algoritmo 2.8), monte um diagrama de tempo com eventos que possibilitem que processos diferentes iniciem épocas diferentes conforme o algoritmo 5.5 – leader-based epoch-change.

![](https://lh5.googleusercontent.com/6A-yPwGh3YksZYdoIAPvcCtprg4TnQcGGYUL4axf6VNzb6SVT3O-SGqNvCJA1SeHln_9fAa8BSRTBic_DyIw=w1853-h981-rw)

**2.** Se processos podem estar em épocas diferentes, como o consenso de época garante que 2 processos quaisquer não decidem diferentemente nas épocas?

Por conta da propriedade EC3 "Eventual Leadership" que garante que para todo processo correto eventualmente irá convergir para um único líder. Enquanto ainda não convergir, a decisão precisará da maioria de processos apoiando um líder e quaisquer 2 líderes precisarão de apoio de algum processo na intersecção.

**3.** O módulo lider driven consensus não tem comunicação remota. Ele utiliza os módulos inferiores. Como o protocolo garante que `<uc, Decide | v>`, no último evento deste algoritmo, faz decisão uniforme?

Caso um processo ainda não tenha decidido, este pode vir à falhar sem ter decidido previamente ou ele pode vir à decidir junto de uma maioria. Mesmo que um processo que decida falhe, o valor irá estar em uma decisão de em uma época futura junto de uma maioria de processos (não havendo processos que tenham tomado diferentes decisões).