# # Configurações do Postgre no ambiente de produção/homologação.

Erros esperados
***

* "Unable to find the requested .Net Framework Data Provider. It may not be installed"

***

Solução: No arquivo C:\Windows\Microsoft.NET\Framework\vXXXXX\Config\machine.config verificar se existe o seguinte, se não existir, adicionar. 

    <configuration>
		<system.data>
		<DbProviderFactories>
		  <add name="Npgsql Data Provider" invariant="Npgsql" description=".Net Data Provider for PostgreSQL" type="Npgsql.NpgsqlFactory, Npgsql, Version=2.2.3.0, Culture=neutral, PublicKeyToken=5d8b90d52f46fda7" support="FF" />```
		</DbProviderFactories>
		</system.data>
    </configuration>

***

* Permissão de acesso ao Servidor Postgres
***

Solução: no arquivo pg_hba.conf adicionar a seguinte linha logo abaixo do IPv4
	<br />-IPv4 local connections:<br />
	`host    all             all             all			  			md5`
### REINICIAR O SERVIDOR DO POSTGRE PELA TELA DE SERVIÇOS DO WINDOWS