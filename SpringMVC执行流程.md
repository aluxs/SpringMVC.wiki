#### SpringMVC

springMVC是一个MVC的开源框架，springMVC=struts2+spring，springMVC就相当于是Struts2加上sring的整合，但是这里有一个疑惑就是，springMVC和spring是什么样的关系呢？这个在百度百科上有一个很好的解释：意思是说，springMVC是spring的一个后续产品，其实就是spring在原有基础上，又提供了web应用的MVC模块，可以简单的把springMVC理解为是spring的一个模块（类似AOP，IOC这样的模块），网络上经常会说springMVC和spring无缝集成，其实springMVC就是spring的一个子模块，所以根本不需要同spring进行整合。

#### SpringMVC流程

![](https://github.com/aluxs/imags/blob/master/springMVC01.jpg)


SpringMVC流程

1、  用户发送请求至前端控制器DispatcherServlet。

2、  DispatcherServlet收到请求调用HandlerMapping处理器映射器。

3、  处理器映射器找到具体的处理器(可以根据xml配置、注解进行查找)，生成处理器对象及处理器拦截器(如果有则生成)一并返回给DispatcherServlet。

4、  DispatcherServlet调用HandlerAdapter处理器适配器。

5、  HandlerAdapter经过适配调用具体的处理器(Controller，也叫后端控制器)。

6、  Controller执行完成返回ModelAndView。

7、  HandlerAdapter将controller执行结果ModelAndView返回给DispatcherServlet。

8、  DispatcherServlet将ModelAndView传给ViewReslover视图解析器。

9、  ViewReslover解析后返回具体View。

10、DispatcherServlet根据View进行渲染视图（即将模型数据填充至视图中）。

11、 DispatcherServlet响应用户。

组件说明：

以下组件通常使用框架提供实现：

DispatcherServlet：作为前端控制器，整个流程控制的中心，控制其它组件执行，统一调度，降低组件之间的耦合性，提高每个组件的扩展性。

HandlerMapping：通过扩展处理器映射器实现不同的映射方式，例如：配置文件方式，实现接口方式，注解方式等。 

HandlAdapter：通过扩展处理器适配器，支持更多类型的处理器。

ViewResolver：通过扩展视图解析器，支持更多类型的视图解析，例如：jsp、freemarker、pdf、excel等。

组件：
1、前端控制器DispatcherServlet（不需要工程师开发）,由框架提供

作用：接收请求，响应结果，相当于转发器，中央处理器。有了dispatcherServlet减少了其它组件之间的耦合度。

用户请求到达前端控制器，它就相当于mvc模式中的c，dispatcherServlet是整个流程控制的中心，由它调用其它组件处理用户的请求，dispatcherServlet的存在降低了组件之间的耦合性。

2、处理器映射器HandlerMapping(不需要工程师开发),由框架提供

作用：根据请求的url查找Handler

HandlerMapping负责根据用户请求找到Handler即处理器，springmvc提供了不同的映射器实现不同的映射方式，例如：配置文件方式，实现接口方式，注解方式等。

3、处理器适配器HandlerAdapter

作用：按照特定规则（HandlerAdapter要求的规则）去执行Handler

通过HandlerAdapter对处理器进行执行，这是适配器模式的应用，通过扩展适配器可以对更多类型的处理器进行执行。

4、处理器Handler(需要工程师开发)
注意：编写Handler时按照HandlerAdapter的要求去做，这样适配器才可以去正确执行Handler

Handler 是继DispatcherServlet前端控制器的后端控制器，在DispatcherServlet的控制下Handler对具体的用户请求进行处理。

由于Handler涉及到具体的用户业务请求，所以一般情况需要工程师根据业务需求开发Handler。

5、视图解析器View resolver(不需要工程师开发),由框架提供

作用：进行视图解析，根据逻辑视图名解析成真正的视图（view）

View Resolver负责将处理结果生成View视图，View Resolver首先根据逻辑视图名解析成物理视图名即具体的页面地址，再生成View视图对象，最后对View进行渲染将处理结果通过页面展示给用户。 springmvc框架提供了很多的View视图类型，包括：jstlView、freemarkerView、pdfView等。

一般情况下需要通过页面标签或页面模版技术将模型数据通过页面展示给用户，需要由工程师根据业务需求开发具体的页面。

6、视图View(需要工程师开发jsp...)

View是一个接口，实现类支持不同的View类型（jsp、freemarker、pdf...）

核心架构的具体流程步骤如下：

1、首先用户发送请求——>DispatcherServlet，前端控制器收到请求后自己不进行处理，而是委托给其他的解析器进行处理，作为统一访问点，进行全局的流程控制；

2、DispatcherServlet——>HandlerMapping， HandlerMapping 将会把请求映射为HandlerExecutionChain 对象（包含一个Handler 处理器（页面控制器）对象、多个HandlerInterceptor 拦截器）对象，通过这种策略模式，很容易添加新的映射策略；

3、DispatcherServlet——>HandlerAdapter，HandlerAdapter 将会把处理器包装为适配器，从而支持多种类型的处理器，即适配器设计模式的应用，从而很容易支持很多类型的处理器；

4、HandlerAdapter——>处理器功能处理方法的调用，HandlerAdapter 将会根据适配的结果调用真正的处理器的功能处理方法，完成功能处理；并返回一个ModelAndView 对象（包含模型数据、逻辑视图名）；

5、ModelAndView的逻辑视图名——> ViewResolver， ViewResolver 将把逻辑视图名解析为具体的View，通过这种策略模式，很容易更换其他视图技术；

6、View——>渲染，View会根据传进来的Model模型数据进行渲染，此处的Model实际是一个Map数据结构，因此很容易支持其他视图技术；

7、返回控制权给DispatcherServlet，由DispatcherServlet返回响应给用户，到此一个流程结束。

下边两个组件通常情况下需要开发：

Handler：处理器，即后端控制器用controller表示。

View：视图，即展示给用户的界面，视图中通常需要标签语言展示模型数据。


MVC：MVC是一种设计模式

MVC的原理图：

![](https://github.com/aluxs/imags/blob/master/mvc.jpg)


分析：

M-Model 模型（完成业务逻辑：有javaBean构成，service+dao+entity）

V-View 视图（做界面的展示  jsp，html……）

C-Controller 控制器（接收请求—>调用模型—>根据结果派发页面）

Springmvc的优点

1.它是基于组件技术的.全部的应用对象,无论控制器和视图,还是业务对象之类的都是 java组件.并且和Spring提供的其他基础结构紧密集成.

2.不依赖于Servlet API(目标虽是如此,但是在实现的时候确实是依赖于Servlet的)

3. 可以任意使用各种视图技术,而不仅仅局限于JSP

4 . 支持各种请求资源的映射策略

5 .它应是易于扩展的


SpringMVC.xml配置

![](https://github.com/aluxs/imags/blob/master/springmvc02.jpg)

 静态资源访问不被拦截：

      <resources mapping="/resources/**" location="/resources/" />

      <resources mapping="/images/**" location="/images/" />

      <resources mapping="/js/**" location="/js/" />

 @RequestMapping的作用

      1). url映射

      2). 窄化请求映射

      3). 限制http请求方法

 controller方法的返回值

    返回ModelAndView 

              需要方法结束时，定义ModelAndView，将model和view分别进行设置。 

     返回string

               如果controller方法返回string，

               1). 表示返回逻辑视图名。真正视图(jsp路径)=前缀+逻辑视图名+后缀

               2). redirect重定向：返回字符串格式为："redirect:queryItem.action"

               3). forward页面转发：返回字符串格式为：“forward:queryItem.action”

    返回void

               在controller方法形参上可以定义request和response，使用request或response指定响应结果：

               1). 使用request转向页面，如下：request.getRequestDispatcher("页面路径").forward(request, response);

               2). 也可以通过response页面重定向：response.sendRedirect("url")

               3). 也可以通过response指定响应结果，例如响应json数据如下：

                    response.setCharacterEncoding("utf-8");

                    response.setContentType("application/json;charset=utf-8");

                    response.getWriter().write("json串");

 参数绑定：

       默认支持的类型

               直接在controller方法形参上定义下边类型的对象，就可以使用这些对象。在参数绑定过程中，如果遇到下边类型直接进行绑定。

               1). HttpServletRequest：通过request对象获取请求信息

               2). HttpServletResponse：通过response处理响应信息

               3). HttpSession：通过session对象得到session中存放的对象

               4). Model/ModelMap：model是一个接口，modelMap是一个接口实现 。作用：将model数据填充到request域。

     简单类型

              通过@RequestParam对简单类型的参数进行绑定。

              如果不使用@RequestParam，要求request传入参数名称和controller方法的形参名称一致，方可绑定成功。

              如果使用@RequestParam，不用限制request传入参数名称和controller方法的形参名称一致。

              通过required属性指定参数是否必须要传入，如果设置为true，没有传入参数，会报错。

      pojo绑定

              页面中input的name和controller的pojo形参中的属性名称一致，将页面中数据绑定到pojo。(usename,age；不需要user.username,user.age)

      自定义参数绑定实现日期类型绑定

              对于controller形参中pojo对象，如果属性中有日期类型，需要自定义参数绑定。将请求日期数据串转成 日期类型，要转换的日期类型和pojo中日期属性的类型保持一致。

 Spring MVC 和 Struts2 对比

      1). Struts2是类级别的拦截， 一个类对应一个request上下文，SpringMVC是方法级别的拦截，一个方法对应一个request上下文，而方法同时又跟一个url对应，所以说从架构本身上SpringMVC 就容易实现restful url

      2). 由上边原因，SpringMVC的方法之间基本上独立的，独享request response数据，请求数据通过参数获取，处理结果通过ModelMap交回给框架，方法之间不共享变量，而Struts2搞的就比较乱，虽然方法

           之间也是独立的，但其所有Action变量是共享的，这不会影响程序运行，却给我们编码 读程序时带来麻烦，每次来了请求就创建一个Action，一个Action对象对应一个request上下文。

      3). 由于Struts2需要针对每个request进行封装，把request，session等servlet生命周期的变量封装成一个一个Map，供给每个Action使用，并保证线程安全，所以在原则上，是比较耗费内存的。

      4). SpringMVC集成了Ajax，使用非常方便，只需一个注解@ResponseBody就可以实现，然后直接返回响应文本即可，而Struts2拦截器集成了Ajax，在Action中处理时一般必须安装插件或者自己

           写代码集成进去，使用起来也相对不方便。

      5). springmvc面向方法开发的（更接近service接口的开发方式），struts2面向类开发。

      6). springmvc可以单例开发，struts2只能是多例开发。

 乱码处理

      1). post乱码

           在web.xml添加post乱码filter：CharacterEncodingFilter

      2). 对于get请求中文参数出现乱码解决方法有两个：

           a. 修改tomcat配置文件添加编码与工程编码一致，如下：

               <Connector URIEncoding="utf-8" connectionTimeout="20000" port="8080" protocol="HTTP/1.1" redirectPort="8443"/>

           b. 对参数进行重新编码：

               String userName = new  String(request.getParamter("userName").getBytes("ISO8859-1"),"utf-8")

               ISO8859-1是tomcat默认编码，需要将tomcat编码后的内容按utf-8编码

 集合类型绑定

      1). 数组绑定：

           controller方法参数使用：(Integer[] itemId)

           页面统一使用:itemId 作为name

      2). list绑定：

           pojo属性名为：itemsList

           页面：itemsList[index].属性名

      3). map 绑定：

           pojo属性名为：Map<String, Object> itemInfo = new HashMap<String, Object>(); 

           页面： <td>姓名：<inputtype="text"name="itemInfo['name']"/>

 spring 校验           

      1). 项目中，通常使用较多是前端的校验，比如页面中js校验。对于安全要求较高点建议在服务端进行校验。

      2). springmvc使用hibernate的校验框架validation(和hibernate没有任何关系)。

           校验思路：页面提交请求的参数，请求到controller方法中，使用validation进行校验。如果校验出错，将错误信息展示到页面。

 数据回显 

      1). @ModelAttribute还可以将方法的返回值传到页面：在方法上加注解@ModelAttribute

      2). 使用最简单方法使用model，可以不用@ModelAttribute：model.addAttribute("id", id);

      3). springmvc默认对pojo数据进行回显。pojo数据传入controller方法后，springmvc自动将pojo数据放到request域，key等于pojo类型（首字母小写）

      4). public String testParam(PrintWriter out, @RequestParam("username") String username) { //out直接输出

异常处理

      springmvc提供全局异常处理器（一个系统只有一个异常处理器）进行统一异常处理。

      系统遇到异常，在程序中手动抛出，dao抛给service、service给controller、controller抛给前端控制器，前端控制器调用全局异常处理器。

![](https://github.com/aluxs/imags/blob/master/springmvc03.jpg)

 上传图片

      1). 在页面form中提交enctype="multipart/form-data"的数据时，需要springmvc对multipart类型的数据进行解析。

      2). 在springmvc.xml中配置multipart类型解析器。

![](https://github.com/aluxs/imags/blob/master/springmvc04.jpg)

 3). 方法中使用：MultipartFile attach (单个文件上传) 或者  MultipartFile[] attachs (多个文件上传)

29. Json处理

       1). 加载json转换的jar包：springmvc中使用jackson的包进行json转换（@requestBody和@responseBody使用下边的包进行json转）

       2). 配置json转换器。在注解适配器RequestMappingHandlerAdapter中加入messageConverters。如果使用<mvc:annotation-driven /> 则会自动加入。

       3). ajax

![](https://github.com/aluxs/imags/blob/master/springmvc05.jpg)

4). Controller (ResponseBody、RequestBody)

![](https://github.com/aluxs/imags/blob/master/springmvc06.jpg)

5). 注意ajax中contentType如果不设置为json类型，则传的参数为key/value类型。上面设置后，传的是json类型。

拦截器：

      1). 定义拦截器，实现HandlerInterceptor接口。接口中提供三个方法。

            a. preHandle ：进入 Handler方法之前执行，用于身份认证、身份授权，比如身份认证，如果认证通过表示当前用户没有登陆，需要此方法拦截不再向下执行

            b. postHandle：进入Handler方法之后，返回modelAndView之前执行，应用场景从modelAndView出发：将公用的模型数据(比如菜单导航)在这里传到视图，也可以在这里统一指定视图

            c. afterCompletion：执行Handler完成执行此方法，应用场景：统一异常处理，统一日志处理

      2). 拦截器配置：

           a. 针对HandlerMapping配置(不推荐)：springmvc拦截器针对HandlerMapping进行拦截设置，如果在某个HandlerMapping中配置拦截，经过该 HandlerMapping映射成功的handler

               最终使用该 拦截器。  (一般不推荐使用)

           b. 类似全局的拦截器：springmvc配置类似全局的拦截器，springmvc框架将配置的类似全局的拦截器注入到每个HandlerMapping中

![](https://github.com/aluxs/imags/blob/master/springmvc07.jpg)

如何启用注解：

      <context:annotation-config/>

      如果使用<context:component-scan base-package="com.tgb.web.controller.annotation"> </context:component-scan>  则上面内容可以省略 

      使用 mvc:annotation-driven代替注解映射器和注解适配器配置

