# Checklist de SEO técnico de lançamento · Barra Nobre Estúdio

Auditoria de 11/12/2026 contra os 20 itens do checklist "Prompt de lançamento de site" (seogenome.com). Nada de dado da empresa foi inventado: o que depende de informação que o site ainda não tem ficou como pendência.

Legenda: ✅ ok · 🔧 corrigido nesta revisão · ⏳ pendente (precisa de dado ou decisão do Osman) · ➖ não se aplica a site de uma página

## O básico
| # | Item | Status | O que foi feito / o que falta |
|---|---|---|---|
| 1 | 404 personalizada com links e contato | 🔧 | Já existia. Ganhou links para Estúdio, Catálogo, Diagnóstico e Obras, e botão do WhatsApp. |
| 2 | robots.txt com sitemap | 🔧 | Tirado o `Disallow` da Política: o bloqueio impedia o Google de ler o `noindex` da página. Agora a página fica fora do índice pelo `noindex`. |
| 3 | Title único com termo principal no início | 🔧 | "Barra Nobre Estúdio" virou "Piso de madeira para arquitetos e incorporadoras no Rio \| Barra Nobre". |
| 4 | Meta description com benefício e chamada | 🔧 | Reescrita com o que o site entrega e "Fale com um especialista". |
| 5 | Links internos com âncora descritiva | 🔧 | Rodapé ganhou mapa do site com âncoras descritivas e o link da Política. |
| 6 | Breadcrumbs (BreadcrumbList) | ➖ | Site de uma página só. Entra quando houver páginas internas (Sobre, serviços, bairros). |
| 7 | Alt nas imagens | ✅🔧 | Todas as fotos de obra já tinham alt. Ganharam largura e altura (evita salto de layout). |
| 8 | Política de privacidade LGPD no rodapé | 🔧⏳ | Link adicionado no rodapé. O texto segue **rascunho**: faltam razão social, CNPJ, e-mail do encarregado e prazo. |
| 9 | GA4 com evento de conversão | 🔧⏳ | Código de medição pronto e **desligado** no fim do `index.html`. Basta preencher o ID `G-...`. A conversão é o clique no WhatsApp (`generate_lead`, com a origem do clique). Antes de ligar, decidir o aviso de cookies. |

## O que faz vender
| # | Item | Status | O que foi feito / o que falta |
|---|---|---|---|
| 10 | Botão principal sem rolar (desktop e celular) | ✅ | "Fale com um especialista" no topo e botões no hero. |
| 11 | Botão fixo no celular sem cobrir conteúdo | ✅ | Barra fixa com espaço reservado no fim da página. |
| 12 | Página de obrigado com noindex | ➖ | Não há formulário que envia para servidor: o diagnóstico e os botões abrem o WhatsApp. A conversão é medida no clique (item 9). |
| 13 | Prazo de resposta perto do contato | ⏳ | O site diz "resposta técnica, não um catálogo", mas não diz em quanto tempo. Precisa do prazo real que a equipe cumpre. |
| 14 | Imagem de compartilhamento e Open Graph | 🔧 | Nova imagem 1200×630 (`img/og-barra-nobre.jpg`, recorte da foto real da escada em espinha), com `og:site_name`, `og:image:alt`, dimensões e tags do X/Twitter. |

## O que faz a IA citar
| # | Item | Status | O que foi feito / o que falta |
|---|---|---|---|
| 15 | FAQ com marcação FAQPage | 🔧 | As 6 perguntas que já estavam na página agora têm `FAQPage` com o mesmo texto. |
| 16 | Casos com resultados concretos | ⏳ | A seção Obras tem fotos e lugares. Falta um case escrito por obra: desafio, solução, metragem e prazo. |
| 17 | Avaliações reais com link para o Perfil da Empresa | ⏳ | Precisa do link do Perfil da Empresa no Google. Não marcar estrelas sobre o próprio negócio. |
| 18 | Mapa e "como chegar" com endereço igual ao do Google | ⏳ | O site só diz "CasaShopping, Barra da Tijuca". Precisa do endereço exato (bloco, loja) igual ao do Perfil da Empresa e do horário. |
| 19 | LocalBusiness consistente com o Google | 🔧⏳ | Schema reorganizado (`@id`, logo, contato comercial, área atendida, especialidades, WebSite e WebPage ligados à empresa). Faltam `streetAddress`, `postalCode`, `openingHours`, `geo` e `sameAs` (Instagram, Perfil da Empresa), que só entram com o dado oficial. |
| 20 | Página "Sobre" com fotos reais da equipe | ⏳ | Existe uma foto real da equipe (`img/equipe-instalacao.jpg`). Falta a página ou seção Sobre com história, anos de mercado e equipe. |

## Para fechar os pendentes, o Osman precisa mandar
1. Endereço completo do showroom e horário, exatamente como no Perfil da Empresa no Google, e o link desse perfil.
2. Links oficiais (Instagram, LinkedIn).
3. Prazo de resposta que a equipe garante.
4. ID do GA4 (ou decidir usar a medição da própria Vercel, que não usa cookies).
5. Dados da Política de Privacidade (razão social, CNPJ, encarregado, prazo).
6. Um ou dois cases com números reais e o texto da seção Sobre.

## Ao ligar o domínio final
Trocar `https://barra-nobre-estudio.vercel.app` em `index.html` (canonical, Open Graph, dados estruturados), `robots.txt` e `sitemap.xml`. Depois, enviar o sitemap no Google Search Console.
