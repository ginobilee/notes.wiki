- [x] React$Element 怎么解？

源码中一堆这样的标识符，又找不到来源。   
flow 是一个静态类型检测的工具。这样的type放在代码中，如果没有获取其声明的途径，一定是会报错的。  
flow也无法检测到其类型。它是怎么工作的呢？  
嗯，终于找到了。这玩意是在flow中声明的。所以在react的库中无法找到它。  
位置: flow/lib/react.js:
```javascript
declare class React$Element<Config> {
  type: ReactClass<Config>;
  props: $PropsOf<Config>;
  key: ?string;
  ref: any;
}
```    
ref:  
https://stackoverflow.com/questions/44374219/what-the-different-between-reactelement-and-reactelement
https://github.com/facebook/flow/blob/02e59773c2941fc05492d551c59f4929e12908d0/lib/react.js#L109-L119  

***

- [x] 但在工程中依然无法即时地看到这个类型的提示，有办法实现么？

将flow中的代码放在react/packages/shared目录中，可以了

***

- [x] react 源码中无法提示变量或标识符的类型  

在vscode里查看react 的源码，始终无法设置类型提示的功能。安装 flow language support插件后，还是如此。  
看flow的官方说明，flow是在开发者install了flow-bin后，手动run起一个flow服务，这个服务会进行类型的检测。  
所以需要flow init和run flow两个步骤。  
在react的源码中，提供了yarn flow这个脚本，它需要继续输入参数dom/dom-browser等来启动。  
但在执行了这个脚本后，仍然没有提示。why?  
***  
- [x] 新建工程尝试flow  

于是新建了一个工程来尝试flow。按照其官方说明，执行`yarn flow init`, 生成.flowconfig；然后`yarn run flow`，就启动flow检测服务。这时在工程中编辑带flow的类型接口(vscode中安装了flow language support插件)，确实会提示type的声明。

***

- [x] 所以为什么在react的源码中没有成功显示？  

奇怪。我新起了一个目录来放react的工程，然后执行 `yarn` 和 `yarn flow fire`。结果就可以显示类型信息了。  
十分奇怪。因为我回到之前的工程，重复上述流程，仍然不会显示...