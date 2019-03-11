1）微信登录接口
    接口地址：https://pet.fangzheng.fun/pet/app/wxLogin
    请求方式：post
    参数：
        code    String   
    成功结果：
    {
      “code”：0，
      “msg”：“success”，
      “token”:"aaaaaaa",
      "memberId":123
    }

   错误结果：
   {
     “code”：500，
     “msg”：“未知异常”
   }