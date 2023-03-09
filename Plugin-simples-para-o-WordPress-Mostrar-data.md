Plugin simples para o WordPress Mostrar data

Passo 1: Crie uma pasta para o seu plugin
Você pode criar uma pasta na pasta "wp-content/plugins" do seu site WordPress. Dê a essa pasta um nome significativo para o seu plugin.

Passo 2: Crie um arquivo PHP principal
Dentro da pasta do seu plugin, crie um arquivo PHP com um nome significativo. Este será o arquivo principal do seu plugin. Por exemplo, "meu-plugin.php". Adicione o seguinte código no início deste arquivo:

<?php
/**
 * Plugin Name: Meu Plugin
 * Plugin URI: http://www.exemplo.com.br/
 * Description: Plugin para demonstração
 * Version: 1.0
 * Author: Seu nome
 * Author URI: http://www.exemplo.com.br/
 */

Neste código, você precisa adicionar as informações do seu plugin, como nome, descrição, autor e versão.

Passo 3: Adicione uma função para o seu plugin
Agora você pode adicionar a funcionalidade do seu plugin. Por exemplo, digamos que você queira adicionar um shortcode simples para exibir a data atual. Adicione a seguinte função no arquivo "meu-plugin.php":

function mostrar_data_atual() {
  return date('d/m/Y');
}
add_shortcode('data_atual', 'mostrar_data_atual');

Nesta função, estamos definindo uma função chamada "mostrar_data_atual", que retorna a data atual formatada como "dd/mm/aaaa". Em seguida, estamos registrando um shortcode chamado "data_atual" usando a função "add_shortcode".

Passo 4: Ative o seu plugin
Agora que você criou o seu plugin, você pode ativá-lo no painel do WordPress. Basta acessar o menu "Plugins" e clicar no botão "Ativar" ao lado do nome do seu plugin.

Aqui está o código completo do seu plugin para WordPress:

<?php
/**
 * Plugin Name: Meu Plugin
 * Plugin URI: http://www.exemplo.com.br/
 * Description: Plugin para demonstração
 * Version: 1.0
 * Author: Seu nome
 * Author URI: http://www.exemplo.com.br/
 */

function mostrar_data_atual() {
  return date('d/m/Y');
}
add_shortcode('data_atual', 'mostrar_data_atual');


PARTE 2 - Quero melhorar o plugin acima, mostrando ele no menu do painel de controle do wordpress

Passo 1: Adicione um hook para a função add_menu_page
O hook add_menu_page é usado para adicionar uma nova página no menu do painel de controle do WordPress. Adicione o seguinte código logo abaixo da função mostrar_data_atual():

function adicionar_pagina_configuracao() {
  add_menu_page(
    'Configurações do Meu Plugin',
    'Meu Plugin',
    'manage_options',
    'configuracoes-meu-plugin',
    'mostrar_pagina_configuracao',
    'dashicons-admin-generic',
    90
  );
}
add_action('admin_menu', 'adicionar_pagina_configuracao');

Neste código, estamos adicionando uma nova página no menu do painel de controle do WordPress com o nome "Configurações do Meu Plugin". O parâmetro "Meu Plugin" é o nome que será exibido no menu. "manage_options" é a capacidade de usuário necessária para acessar a página. "configuracoes-meu-plugin" é o slug da página, usado para identificá-la. "mostrar_pagina_configuracao" é a função que será chamada quando a página for acessada. "dashicons-admin-generic" é o ícone que será exibido na página. "90" é a posição da página no menu.

Passo 2: Adicione uma função para mostrar a página de configuração
Adicione a seguinte função abaixo da função mostrar_data_atual():

function mostrar_pagina_configuracao() {
  ?>
  <div class="wrap">
    <h1>Configurações do Meu Plugin</h1>
    <form method="post" action="options.php">
      <?php settings_fields('configuracoes-meu-plugin-group'); ?>
      <?php do_settings_sections('configuracoes-meu-plugin'); ?>
      <?php submit_button(); ?>
    </form>
  </div>
  <?php
}

Nesta função, estamos exibindo o HTML da página de configuração. Este exemplo é simples, mas você pode adicionar mais campos e opções à sua página de configuração.

Passo 3: Adicione campos de configuração
Adicione o seguinte código abaixo da função adicionar_pagina_configuracao():

function adicionar_campos_configuracao() {
  add_settings_section(
    'configuracoes-meu-plugin-section',
    'Configurações do Meu Plugin',
    'mostrar_descricao_configuracao',
    'configuracoes-meu-plugin'
  );
  
  add_settings_field(
    'data_atual_formato',
    'Formato da Data Atual',
    'mostrar_campo_formato_data_atual',
    'configuracoes-meu-plugin',
    'configuracoes-meu-plugin-section'
  );
  
  register_setting(
    'configuracoes-meu-plugin-group',
    'data_atual_formato'
  );
}
add_action('admin_init', 'adicionar_campos_configuracao');

Neste código, estamos adicionando uma seção e um campo de configuração na página de configuração. A função add_settings_section é usada para adicionar uma nova seção à página de configuração. A função add_settings_field é usada para adicionar um campo de configuração à seção. A função register_setting é usada para registrar o campo de configuração para uso posterior.

Passo 4: Adicione as funções para mostrar a descrição e o campo de configuração
Adicione as seguintes funções abaixo da função adicionar_campos_configuracao():

function mostrar_descricao_configuracao() {
  echo '<p>Configure o formato da data atual exibida pelo plugin.</p>';
}

function mostrar_campo_formato_data_atual() {
  $formato = get_option('data_atual_formato', 'd/m/Y');
  echo '<input type="text" name="data_atual_formato" value="' . esc_attr($formato) . '" />';
}

A função mostrar_descricao_configuracao exibe uma breve descrição da seção de configurações. A função mostrar_campo_formato_data_atual exibe o campo de configuração para o formato da data atual. A função get_option é usada para obter o valor atual do campo de configuração. O parâmetro "d/m/Y" é o valor padrão que será usado se nenhum valor for definido.

Passo 5: Salvar as configurações
Por fim, adicione o seguinte código no início da função mostrar_data_atual():

$data_atual_formato = get_option('data_atual_formato', 'd/m/Y');
$data_atual = date($data_atual_formato);

Este código obtém o valor atual do campo de configuração "data_atual_formato" e usa-o para formatar a data atual.

Isso deve ser suficiente para adicionar uma página de configuração para o seu plugin no menu do painel de controle do WordPress e permitir que os usuários configurem as opções do plugin. Lembre-se de que este é apenas um exemplo simples e que você pode adicionar mais campos e opções à sua página de configuração, dependendo das necessidades do seu plugin.

PARTE 3 - quero melhorar o plugin acima, onde seja possível criar um shortcode que mostre essa data em qualquer pagina que eu coloca-lo

Passo 1: Adicione a função para criar o shortcode
Adicione a seguinte função ao seu plugin:

function data_atual_shortcode() {
  $data_atual_formato = get_option('data_atual_formato', 'd/m/Y');
  $data_atual = date($data_atual_formato);
  return $data_atual;
}
add_shortcode('data_atual', 'data_atual_shortcode');

Esta função cria um shortcode chamado "data_atual" que, quando usado em uma página ou postagem do WordPress, exibe a data atual formatada de acordo com as configurações definidas na página de configuração do plugin.

Passo 2: Usando o shortcode
Agora, em qualquer página ou postagem, você pode adicionar o shortcode [data_atual] para exibir a data atual formatada. Quando a página for renderizada pelo WordPress, o shortcode será substituído pela data atual, de acordo com as configurações do plugin.

Com essas alterações, o seu plugin agora permitirá que os usuários exibam a data atual em qualquer página ou postagem usando o shortcode [data_atual].