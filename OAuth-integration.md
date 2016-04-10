provider   -->   prov.&client   -->   client(scope from gl.mathhub)  
github   -->   gl.mathhub   -->   mathub


[github omniauth](http://doc.gitlab.com/ce/integration/github.html)  
[gitlab omniauth](http://doc.gitlab.com/ce/integration/omniauth.html)  

[gitlab as oauth-provider](http://doc.gitlab.com/ce/integration/oauth_provider.html)  
[gitlab as oauth-client](http://doc.gitlab.com/ce/api/oauth2.html)

[gitlab oauth-client config template](https://gitlab.com/gitlab-org/omnibus-gitlab/blob/master/files/gitlab-config-template/gitlab.rb.template) (line 156)  
[gitlab oauth-client config explanation](https://github.com/gitlabhq/gitlabhq/blob/master/config/gitlab.yml.example) (line 281)  


run the following comands after configuration:  
`sudo gitlab-ctl reconfigure`  
`sudo gitlab-ctl restart`  


config (/etc/gitlab/gitlab.rb):
```
gitlab_rails['omniauth_enabled'] = true
gitlab_rails['omniauth_allow_single_sign_on'] = ['github']
gitlab_rails['omniauth_auto_sign_in_with_provider'] = false
gitlab_rails['omniauth_block_auto_created_users'] = false
gitlab_rails['omniauth_auto_link_ldap_user'] = false
gitlab_rails['omniauth_auto_link_saml_user'] = false
gitlab_rails['omniauth_providers'] = [
  {
    "name" => "github",
    "app_id" => "YOUR_APP_ID",
    "app_secret" => "YOUR_APP_SECRET",
    "url" => "https://github.com/",
    "args" => { "scope" => "user:email" }
  }
]
```


### Gitlab ==> mathhub connection
_auth endpoint_  
https://gl.mathhub.info/oauth/authorize  
_token endpoint_  
https://gl.mathhub.info/oauth/token  
_userinfo endpoint_  
https://gl.mathhub.info/api/v3/%scope%

for %scope% documentation check [here](http://doc.gitlab.com/ce/api/)

_see <https://kanboard.net/plugin/gitlab-auth> under "Custom endpoints for self-hosted Gitlab"_