# JLPT Flashcards

Coleção de flashcards Anki para o JLPT N5 e N4, com vocabulário, kanji, gramática, expressões e compreensão auditiva.

## Baralhos

| Baralho | Cartões | Conteúdo |
|---|---:|---|
| Compreensão Auditiva | 2.526 | Kaishi 1.5k PT-BR (1.500) e Core 2000 (1.026) |
| Gramática e Expressões | 676 | N5 (Tuttle Publishing, 347) e N4 (329) |
| Kanji Sistemático Hirakan | 325 | N5 (131) e N4 (194) |
| Vocabulário Sistemático Hirakan | 2.760 | N5 (1.327) e N4 (1.433) |
| Vocabulário Sistemático Rikai | 569 | N5 (514) e N4 (55) |
| **Total** | **6.856** | |

Os arquivos `.apkg` são disponibilizados nas **Releases** do repositório. Consulte [o catálogo de baralhos](anki/README.md) para detalhes e instruções.

## Planejamento

- [Cronograma JLPT N5](cronogramas/JLPT-N5.md)
- [Cronograma JLPT N4 — 2027](cronogramas/JLPT-N4-2027.md)
- [KanjiStudy — N5](kanjistudy/N5.txt)
- [KanjiStudy — N4](kanjistudy/N4.txt)

## Sequência de estudos do N4

1. Compreensão Auditiva, Vocabulário Hirakan e Kanji Hirakan + KanjiStudy.
2. Ao terminar os cartões novos de Kanji, iniciar o Vocabulário Rikai.
3. Ao terminar o Rikai, iniciar Gramática e Expressões.
4. Continuar as revisões dos baralhos já concluídos.

A leitura dos materiais Rikai N4 acompanha o estudo durante os dias úteis. O cronograma contém as datas e atividades completas.

## Fontes e direitos

Material de estudo organizado a partir de Hirakan, Rikai, Kaishi 1.5k, Core 2000 e Tuttle Publishing, além de conteúdo autoral e adaptações. Os direitos dos materiais de terceiros permanecem com seus respectivos titulares. Não há licença geral concedida para redistribuição destes conteúdos. Manter os materiais restritos ao uso autorizado; verificar as licenças antes de compartilhar ou publicar arquivos de terceiros.

## Como publicar a primeira versão

1. Crie o repositório `jlpt-flashcards` na organização desejada, com visibilidade privada.
2. Extraia este ZIP. Envie os arquivos e pastas deste diretório para a raiz do repositório, exceto `release-assets/`, que deve ficar fora dos commits. Inclua `.gitignore`.
3. Abra Releases → Draft a new release. Crie a tag `v1.0.0` e use o título `JLPT Flashcards — v1.0.0`.
4. Anexe os cinco arquivos `.apkg` e `SHA256SUMS.txt` da pasta `release-assets/`. Não envie os baralhos como commits.
5. Publique a Release apenas se tiver autorização para compartilhar todos os materiais.

O ZIP inteiro é um pacote para preparação local. Não o envie ao GitHub como um único arquivo de commit. Os decks não incluem histórico de revisões, e os cronogramas preservam as datas e referências do planejamento anterior. Não são backups de coleção. A importação em um dispositivo com progresso existente deve ser feita com cuidado.
