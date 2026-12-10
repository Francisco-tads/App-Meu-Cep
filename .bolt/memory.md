# Project memory

## Product intent & audience

- App brasileiro de consulta de CEP: usuário digita um CEP, recebe endereço (rua) e pode abrir o mapa.
- Novo fluxo: após buscar o CEP, campo opcional para digitar o número do endereço; botão "Ver no Mapa" (ou Enter) abre o Google Maps apontando para rua + número (sem número, abre só a rua) para localização mais precisa.
- Público: usuários no Brasil; conteúdo em português.

## Brand personality & voice

- Tom amigável, simples e útil (ex.: aviso claro para CEP inexistente).

## Visual design & UX direction

- Existe um arquivo de estilos dedicado; novos componentes devem seguir o visual existente.
- Campo de número estilizado em azul com ícone de pin, coerente com a UI atual.
- Interações: busca de CEP e envio do número funcionam ao apertar Enter; botão explícito "Ver no Mapa".

## Decisions, constraints & rationale

- Número do endereço é opcional — se vazio, o mapa abre apenas com a rua.
- Geocodificação/abertura de mapa feita via Google Maps (deep link) usando endereço completo rua + número.
- ViaCEP (ou serviço similar) para consulta de CEP; CEPs inexistentes retornam aviso de erro em vez de dados em branco.

## Open questions & assumptions

- Assume-se que o Google Maps é o serviço de mapa preferido do usuário.
- Não definido se haverá mapa embutido no app ou apenas deep link externo.