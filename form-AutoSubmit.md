## Create an auto submit form

```javascript
  <i class="fa fa-cog fa-spin fa-3x"></i>
  <br/>
  <br/>
  <div>Vous allez être redirigé. Veuillez patientier.</div>
  <div>Si la redirection ne fonctionne pas, cliquez sur le bouton ci-dessous.</div>
  <br/>
  <form name="loginform" action="{{action}}" method="post">
    <input type="hidden" name="param1" value="{{param1}}" />
    <input type="hidden" name="param2" value="{{param2}}" />
    <input type="submit" name="submitBtn" class="btn" value="Cliquez ici" />
  </form>
  <script type="text/javascript">
    $(function(){
      setTimeout(function(){
        $("form[name='loginform']").submit();
      },10);
    });
  </script>
```

## Form JSON

http://darobin.github.io/formic/specs/json/ 