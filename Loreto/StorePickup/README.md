# Loreto_StorePickup

## Versão Magento

Desenvolvido para Magento 2.4.x

## Descrição

Módulo de método de entrega personalizado denominado:

Retirado na Loja

Características:

- Não realiza cotação de frete.
- Valor do frete igual a R$ 0,00.
- Disponível para seleção no checkout.
- Método salvo junto ao pedido.

## Instalação

Copiar o módulo para:

app/code/Loreto/StorePickup

Executar:

php bin/magento module:enable Loreto_StorePickup

php bin/magento setup:upgrade

php bin/magento cache:flush

## Estrutura

Loreto/
└── StorePickup
