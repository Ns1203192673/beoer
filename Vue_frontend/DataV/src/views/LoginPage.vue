<template>
<div class="mainContainer">
    <div class="loginAd"></div>
    <div class="loginArea">
      <div class="nav">
        <div class="btnContainer">
          <div class="navBtn" @click="TopicChange">切换主题</div>
          <div class="navBtn"></div>
          <div class="navBtn"></div>
        </div>
      </div>
        <div class="loginContainer">
         <!--登录-----------------------------------------------------------------> 
          <div 
            class="CenterBox"
               v-if="login"
             > 
              <h2>请您登录</h2>
               <el-form
                  :model="LoginForm"
                  :rules="LoginRules"
                  ref="loginFormRef"
               >
                 <el-form-item prop="account" >
                  <el-input
                   v-model="LoginForm.account"
                   placeholder="请输入账号"

    
                  />
                 </el-form-item>
                 <el-form-item prop="pwd">
                  <el-input
                   v-model="LoginForm.password"
                   type="password"
                   placeholder-="请输入密码"
                  />
                 </el-form-item>
                <el-form-item>
                  <el-button
                    type="primary"
                    class="loginBtn"
                    @click="handleLogin"
                  >
                  </el-button>  

                </el-form-item>
               </el-form>
               <div 
                  @click="regist" 
              >
                 <p>未注册? 点击注册</p>
               </div>
       <!--注册------------------------------------------------------------------------------------------->
               <div  v-if="regist" >
                <div class="input-group">
                  <el-input
                    :type="showPassword ? 'text' : 'password'"
                    v-model="password"
                    @input="validatePassword"
                    placeholder="请输入密码"
                  />
                  <button @click="showPassword = !showPassword">
                    {{ showPassword ? '👁️' : '👁️‍🗨️' }}
                  </button>
                </div>
                <div class="strength-meter">
                  强度: {{ strengthLevel }}%
                  <progress :value="strengthLevel" max="100"></progress>
                </div>
                <ul class="rules-list">
                  <li 
                    v-for="rule in rules"
                    :key="rule.id"
                    :class="{ 'passed': rule.valid }"
                  >
                    {{ rule.valid ? '✓' : '✗' }} {{ rule.text }}
                  </li>
                </ul>
               </div>
              <!--------------------------------------------------------->
            </div> 
          
      
          
              </div>




            
        </div>
    </div>


          
</template>
<script>
 
 export default {
        data(){
            return {
              LoginForm:{
                account:'',
                password:'',
              },
              RegistForm:{
                account:'',
                password:'',
                Secpassword:'',
              },
              LoginRules:{
                account:[{required:true, message:'请输入账号', trigger:'blur'}],
                password:[{required:true, message:'请输入密码', trigger:'blur'}]
              },
              RegisterRules:{

              },
              register:false,
              loginer:true,
              pwdTips:false,
              correct:false,
            //注册验证
              regLength: false,
              regUppercase:false,
              regLowercase:false,
              regSpecial:false
             

            }
        },
        methods:{
         TopicChange(){
                const root = document.documentElement;
                root.getAttribute('data-theme') == 'dark' 
                ? root.removeAttribute('data-theme') 
                : root.setAttribute('data-theme', 'dark'

         )},
        openRegist(){
                this.register = true

         

        },

        //提交模块 
         handleLogin(){
                //  let json ={ ...this.LoginForm}
                //  let _this = this;
                //  _this.axios.post(`${_this.baseurl}/user/userLogin`,json, {
                //     headers:{
                //        "Content-Type":"application/json",
                //        "Authorization":''
                //     }
                //  }).then(function(res){
                //    if(res.data.code == 1){
                //       localStorage.setItem('token',res.data.token);
                //       console.log(localStorage.getItem.token)//调试用
                //       setTimeout(() =>{_this.$router.replace({
                //          path:'/index'
                //       })},100)
                //    }else{
                //       alert(res.data.msg);
                //    }
                //  })
         },
        handleRegist(){
          
                //  let json ={ ...this.LoginForm}
                //  let _this = this;
                //  _this.axios.post(`${_this.baseurl}/user/userRegist`,json, {
                //     headers:{
                //        "Content-Type":"application/json",
                //        "Authorization":''
                //     }
                //  }).then(function(res){
                //    if(res.data.code == 1){
                //       localStorage.setItem('token',res.data.token);
                //       console.log(localStorage.getItem.token)//调试用
                //       setTimeout(() =>{_this.$router.replace({
                //          path:'/index'
                //       })},100)
                //    }else{
                //       alert(res.data.msg);
                //    }
                //  })
        }, 
      // 验证部分 
         registerVerify(){
              this.regLength = this.RegistForm.password.length
              this.regLowercase = /[a-z]/.test(this.RegistForm.password);
              this.regSpecial = /[!@#$%^&*]/.test(this.RegistForm.password);
              this.regUppercase = /[A-Z]/.test(this.RegistForm.password);
              updateUI();
              },
           updateUI(){
              
           }   
            }
         }
        
       

            
          

</script>

<style>

* {
  margin: 0;
  padding: 0;
  box-sizing: border-box; 
}
:root{ --ad:aqua;

       --nav:rgb(247,247,247); 
       --navBorder:solid black 1px;

       --loginContainer:rgb(200, 200, 200); 
       --loginBox:rgb(255,255,255); 

       --navBtn:rgb(133, 174, 174);
       --navbtnBorder:#333;
      }



[data-theme='dark'] { 
     --ad:gray;
       --nav:rgb(247,247,247); 
       --navBorder:solid white 1px;
      
       --loginContainer:rgb(95, 93, 93); 
       --loginBox:rgb(168, 168, 168); 

       --navBtn:rgb(64, 66, 66);
       --navbtnBorder:#cfcccc;
 }


  .mainContainer{
    display: flex;
    position: absolute;
    height: 100vh;
    width:100vw;
  }
  .loginAd{
    height: 100%;
    width:15%;
   
    background-color:    var(--ad);/*  aque*/ 
  }
  .loginArea{
    height:100%;
    width:85%;
   
  }
  
  
.nav{
    width: 100%;
    height: 10%;
    background-color:var(--nav); /*rgb(247, 247, 247);*/
    display: flex;
    justify-content: end;
    gap: 5px;
    border-bottom:  var(--navBorder) /*solid black 1px;*/
  }
  .btnContainer{
    display: flex;
    gap:5px;
    margin-right: 10px;
  }
  .loginContainer{
    width: 100%;
    height: 90%;
    display: flex;
    align-items: center;
    justify-content: center;
    background-color:var(--loginContainer) /* rgb(200, 200, 200);*/
  }
  .CenterBox{
    background-color:var(--loginBox); /*rgb(255, 255, 255);*/
    display: flex;
    flex-direction: column;
    gap:10px;
    height:500px;
    width:400px;
    padding: 10px;
    border-radius: 2px;
  }

  .strengtn-meter{
     display: flex;
  }

  .navBtn{
    height:100%;
    width:80px;
    position:relative;
    background-color: var(--navBtn);   /* rgb(133, 174, 174);*/
  }
  .navBtn::after{
    content: '';
    position: absolute;
    top:50%;
    right: 0;
    transform:translateY(-50%);
    width:2px;
    height:60px;
    background:var(--navBtnBorder);  /*#333 ;*/
  }
  
</style>




