We try to explain by example here, so adopt the strategies to your scenario accordingly.

# <a name="More_Examples"></a>More Examples[](#More_Examples)

<pre class="prettyprint"><span class="lit">@PluginImplementation</span><span class="pln">  
</span><span class="lit">@Author</span><span class="pun">(</span><span class="pln">name</span><span class="pun">=</span><span class="str">"Ralf Biedert"</span><span class="pun">)</span><span class="pln">  
</span><span class="kwd">public</span> <span class="pln"></span> <span class="kwd">class</span> <span class="pln"></span> <span class="typ">BigPluginImpl</span> <span class="pln"></span> <span class="kwd">implements</span> <span class="pln"></span> <span class="typ">BigPlugin</span> <span class="pln"></span> <span class="pun">{</span><span class="pln">   </span> <span class="lit">@InjectPlugin</span><span class="pln">   </span> <span class="kwd">public</span> <span class="pln"></span> <span class="typ">CoolPlugin</span> <span class="pln">coolPlugin</span><span class="pun">;</span><span class="pln">   </span> <span class="lit">@InjectPlugin</span><span class="pln">   </span> <span class="kwd">public</span> <span class="pln"></span> <span class="typ">InformationBroker</span> <span class="pln">broker</span><span class="pun">;</span><span class="pln">   </span> <span class="lit">@Thread</span><span class="pln">   </span> <span class="kwd">public</span> <span class="pln"></span> <span class="kwd">void</span> <span class="pln">backgroundTask</span><span class="pun">()</span> <span class="pln"></span> <span class="pun">{</span><span class="pln">       </span> <span class="kwd">while</span><span class="pun">(</span><span class="kwd">true</span><span class="pun">)</span> <span class="pln">broker</span><span class="pun">.</span><span class="pln">publish</span><span class="pun">(</span><span class="kwd">new</span> <span class="pln"></span> <span class="typ">StringItem</span><span class="pun">(</span><span class="str">"item:uri"</span><span class="pun">,</span> <span class="pln"></span> <span class="str">"value"</span><span class="pun">));</span><span class="pln">   </span> <span class="pun">}</span><span class="pln">   </span> <span class="lit">@Init</span><span class="pln">   </span> <span class="kwd">public</span> <span class="pln"></span> <span class="kwd">void</span> <span class="pln">init</span><span class="pun">()</span> <span class="pln"></span> <span class="pun">{</span><span class="pln">  
        connectDevice</span><span class="pun">();</span><span class="pln">   </span> <span class="pun">}</span><span class="pln">   </span> <span class="lit">@Shutdown</span><span class="pln">   </span> <span class="kwd">public</span> <span class="pln"></span> <span class="kwd">void</span> <span class="pln">shutdown</span><span class="pun">()</span> <span class="pln"></span> <span class="pun">{</span><span class="pln">  
        sayGoodbye</span><span class="pun">()</span><span class="pln">   </span> <span class="pun">}</span><span class="pln">   </span> <span class="lit">@Capabilities</span><span class="pln">   </span> <span class="kwd">public</span> <span class="pln"></span> <span class="typ">String</span><span class="pun">[]</span> <span class="pln">caps</span><span class="pun">()</span> <span class="pln"></span> <span class="pun">{</span><span class="pln">       </span> <span class="kwd">return</span> <span class="pln"></span> <span class="kwd">new</span> <span class="pln"></span> <span class="typ">String</span><span class="pun">[]</span> <span class="pln"></span> <span class="pun">{</span><span class="str">"mimetype/big"</span><span class="pun">,</span> <span class="pln"></span> <span class="str">"functionality:example"</span><span class="pun">};</span><span class="pln">   </span> <span class="pun">}</span><span class="pln">   </span> <span class="lit">@PluginLoaded</span><span class="pln">   </span> <span class="kwd">public</span> <span class="pln"></span> <span class="kwd">void</span> <span class="pln">newPlugin</span><span class="pun">(</span><span class="typ">RemoteAPI</span> <span class="pln">plugin</span><span class="pun">)</span> <span class="pln"></span> <span class="pun">{</span><span class="pln">       </span> <span class="typ">System</span><span class="pun">.</span><span class="kwd">out</span><span class="pun">.</span><span class="pln">printf</span><span class="pun">(</span><span class="str">"Detected new plugin "</span> <span class="pln"></span> <span class="pun">+</span> <span class="pln">plugin</span><span class="pun">);</span><span class="pln">   </span> <span class="pun">}</span><span class="pln">  
</span><span class="pun">}</span></pre>

# <a name="JSPF_and_Scala"></a>JSPF and Scala[](#JSPF_and_Scala)

Starting with v0.8, implementing plugins in Scala should work well. The only noticeable difference is the use of InjectPlugin:

<pre class="prettyprint"><span class="lit">@PluginImplementation</span><span class="pln">  
</span><span class="kwd">class</span> <span class="pln"></span> <span class="typ">TestScalaBusImpl</span> <span class="pln"></span> <span class="kwd">extends</span> <span class="pln"></span> <span class="typ">TestBus</span> <span class="pln"></span> <span class="pun">{</span><span class="pln">   </span> <span class="com">// Use InjectPlugin like this (JSPF v0.8 with Scala 2.8)</span><span class="pln">   </span> <span class="pun">@(</span><span class="typ">InjectPlugin</span> <span class="pln"></span> <span class="lit">@beanSetter</span><span class="pun">)</span> <span class="pln">    
   </span> <span class="lit">@BeanProperty</span><span class="pln">   </span> <span class="kwd">var</span> <span class="pln">pm</span><span class="pun">:</span><span class="typ">PluginManager</span> <span class="pln"></span> <span class="pun">=</span> <span class="pln"></span> <span class="kwd">null</span><span class="pln">            
   </span> <span class="lit">@Override</span><span class="pln">   </span> <span class="kwd">def</span> <span class="pln">sendOnBus</span><span class="pun">()</span> <span class="pln"></span> <span class="pun">=</span> <span class="pln"></span> <span class="pun">{</span> <span class="pln"></span> <span class="pun">}</span><span class="pln">          
   </span> <span class="lit">@Init</span><span class="pln">   </span> <span class="kwd">def</span> <span class="pln">init</span><span class="pun">()</span> <span class="pln"></span> <span class="pun">=</span> <span class="pln"></span> <span class="pun">{</span><span class="pln">  
        println</span><span class="pun">(</span><span class="str">"Hello World"</span><span class="pun">)</span><span class="pln">   </span> <span class="pun">}</span><span class="pln">      
   </span> <span class="lit">@PluginLoaded</span><span class="pun">()</span><span class="pln">   </span> <span class="kwd">def</span> <span class="pln">newPlugin</span><span class="pun">(</span><span class="pln">p</span><span class="pun">:</span><span class="typ">Plugin</span><span class="pun">)</span> <span class="pln"></span> <span class="pun">=</span> <span class="pln"></span> <span class="pun">{</span><span class="pln">  
        println</span><span class="pun">(</span><span class="str">"loaded + "</span> <span class="pln"></span> <span class="pun">+</span> <span class="pln">p</span><span class="pun">)</span><span class="pln">   </span> <span class="pun">}</span><span class="pln">  
</span><span class="pun">}</span></pre>

# <a name="Exporting_and_Importing_Plugins_over_the_Net"></a>Exporting and Importing Plugins over the Net[](#Exporting_and_Importing_Plugins_over_the_Net)

Exporting and importing is really easy. And the best thing is: you don't have to hassle with host names or port numbers.

<pre class="prettyprint"><span class="com">// Get exporter, this one uses Lipe</span><span class="pln">  
</span><span class="typ">RemoteAPI</span> <span class="pln">remote</span> <span class="pun">=</span> <span class="pln">pm</span><span class="pun">.</span><span class="pln">getPlugin</span><span class="pun">(</span><span class="typ">RemoteAPILipe</span><span class="pun">.</span><span class="kwd">class</span><span class="pun">)</span><span class="pln">  

</span><span class="com">// after this line returns the plugin is exported</span><span class="pln">  
remote</span><span class="pun">.</span><span class="pln">exportPlugin</span><span class="pun">(</span><span class="pln">myPlugin</span><span class="pun">);</span><span class="pln">  

</span><span class="com">// import it again over the network, detect its location automatically</span><span class="pln">  
</span><span class="typ">MyPlugin</span> <span class="pln">myPluginNetwork</span> <span class="pun">=</span> <span class="pln">remote</span><span class="pun">.</span><span class="pln">getRemoteProxy</span><span class="pun">(</span><span class="kwd">new</span> <span class="pln">URI</span><span class="pun">(</span><span class="str">"discover://any"</span><span class="pun">),</span> <span class="pln"></span> <span class="typ">MyPlugin</span><span class="pun">.</span><span class="kwd">class</span><span class="pun">);</span><span class="pln">  

</span><span class="com">// Also supported</span><span class="pln">  
</span><span class="com">//     discover://nearest  - If several sources are found, use the one with the lowest ping</span><span class="pln">  
</span><span class="com">//     discover://youngest  - Use the one with the least uptime (e.g., the one just started)</span><span class="pln">  
</span><span class="com">//     discover://oldest  - Use the one with the longest uptime</span></pre>

Note: It is recommended that you use either _any_ or _nearest_, as both will be the fastest methods if the remote endpoint resides on the same machine. This is, however, no requirement, the other options work as well.

# <a name="Enable_Caching"></a>Enable Caching[](#Enable_Caching)

The following code should give you faster loading times after the first startup:

<pre class="prettyprint"><span class="kwd">final</span> <span class="pln"></span> <span class="typ">JSPFProperties</span> <span class="pln">props</span> <span class="pun">=</span> <span class="pln"></span> <span class="kwd">new</span> <span class="pln"></span> <span class="typ">JSPFProperties</span><span class="pun">();</span><span class="pln">  

props</span><span class="pun">.</span><span class="pln">setProperty</span><span class="pun">(</span><span class="typ">PluginManager</span><span class="pun">.</span><span class="kwd">class</span><span class="pun">,</span> <span class="pln"></span> <span class="str">"cache.enabled"</span><span class="pun">,</span> <span class="pln"></span> <span class="str">"true"</span><span class="pun">);</span><span class="pln">  
props</span><span class="pun">.</span><span class="pln">setProperty</span><span class="pun">(</span><span class="typ">PluginManager</span><span class="pun">.</span><span class="kwd">class</span><span class="pun">,</span> <span class="pln"></span> <span class="str">"cache.mode"</span><span class="pun">,</span> <span class="pln">   </span><span class="str">"weak"</span><span class="pun">);</span> <span class="pln"></span> <span class="com">//optional</span><span class="pln">  
props</span><span class="pun">.</span><span class="pln">setProperty</span><span class="pun">(</span><span class="typ">PluginManager</span><span class="pun">.</span><span class="kwd">class</span><span class="pun">,</span> <span class="pln"></span> <span class="str">"cache.file"</span><span class="pun">,</span> <span class="pln">   </span><span class="str">"jspf.cache"</span><span class="pun">);</span><span class="pln">  

</span><span class="typ">PluginManager</span> <span class="pln">pm</span> <span class="pun">=</span> <span class="pln"></span> <span class="typ">PluginManagerFactory</span><span class="pun">.</span><span class="pln">createPluginManager</span><span class="pun">(</span><span class="pln">props</span><span class="pun">);</span></pre>

# <a name="Understanding_Options"></a>Understanding Options[](#Understanding_Options)

Good software has small and intuitive interfaces. At the same time however, you want them to be extensible and flexible. For the JSPF we created a flexible options mechanism which allows for both. Lets have a look at the PluginManager interface, the one you'll be in contact most frequently:

<pre class="prettyprint"><span class="kwd">public</span> <span class="pln"></span> <span class="kwd">interface</span> <span class="pln"></span> <span class="typ">PluginManager</span> <span class="pln"></span> <span class="kwd">extends</span> <span class="pln"></span> <span class="typ">Plugin</span> <span class="pln"></span> <span class="pun">{</span><span class="pln">   </span> <span class="com">/** Adds plugins from a given source*/</span><span class="pln">   </span> <span class="kwd">public</span> <span class="pln"></span> <span class="kwd">void</span> <span class="pln">addPluginsFrom</span><span class="pun">(</span><span class="pln">URI url</span><span class="pun">,</span> <span class="pln"></span> <span class="typ">AddPluginsFromOption</span><span class="pun">...</span> <span class="pln">options</span><span class="pun">);</span><span class="pln">   </span> <span class="com">/** Returns a given plugin */</span><span class="pln">   </span> <span class="kwd">public</span> <span class="pln"></span> <span class="pun"><</span><span class="pln">P</span> <span class="kwd">extends</span> <span class="pln"></span> <span class="typ">Plugin</span><span class="pun">></span> <span class="pln">P getPlugin</span><span class="pun">(</span><span class="typ">Class</span><span class="pun"><</span><span class="pln">P</span><span class="pun">></span> <span class="pln">plugin</span><span class="pun">,</span> <span class="pln"></span> <span class="typ">GetPluginOption</span><span class="pun">...</span> <span class="pln">options</span><span class="pun">);</span><span class="pln">   </span> <span class="com">/** Shuts down this manager. */</span><span class="pln">   </span> <span class="kwd">public</span> <span class="pln"></span> <span class="kwd">void</span> <span class="pln">shutdown</span><span class="pun">();</span><span class="pln">  
</span><span class="pun">}</span></pre>

As you can see, it only has three methods (an no overloads) and still enables you to perform many more operations in detail that are implicitly available. A very simple example of an unnecessary method is _pluginExists(Plugin p)_, which can just be imitated by calling _getPlugin()_ and checking for a null value. However, there are even more possibilities.

Often it is the case that you want to provide a core set of functions along with a number of _derivates_ of these, which behave differently but do, in principle, almost the same thing. In the case above this could be _getPlugin()_, in it's standard definition the functions says _"I return you an object implementing the given interface, I suppose you don't care which one."_. However, very often you also want to provide derivations of the base functionality. This is where options come into play. How do they work?

Options in our framework always look the same. Like in the example above you have, you have a "_base call_" which takes a (very small) number of fixed parameters, like a Plugin-class in this case, and a varargs set of objects implementing a given interfaces specific to the method:

<pre class="prettyprint"><span class="pln">   </span> <span class="kwd">public</span> <span class="pln"></span> <span class="pun"><</span><span class="pln">P</span> <span class="kwd">extends</span> <span class="pln"></span> <span class="typ">Plugin</span><span class="pun">></span> <span class="pln">P getPlugin</span><span class="pun">(</span><span class="typ">Class</span><span class="pun"><</span><span class="pln">P</span><span class="pun">></span> <span class="pln">plugin</span><span class="pun">,</span> <span class="pln"></span> <span class="typ">GetPluginOption</span><span class="pun">...</span> <span class="pln">options</span><span class="pun">);</span></pre>

This mechanism has a number of advantages:

*   All options are type safe. You can only pass options which have been specifically designed for the method. It is (more or less) impossible to accidentally pass an object the method wouldn't expect, or at least gracefully ignore.

*   The number of options is unlimited. You can pass zero or twenty of them and you don't have to define the number or their order beforehand.

*   Options can be added or removed later on without changing the interface.

*   In case no options are needed by the user, he doesn't even see them, as unused varargs don't have to be mentioned or set to null.

Calls to the method _getPlugin()_ can be seen below. All of them are accepted by the same method.

<pre class="prettyprint"><span class="pln">pm</span><span class="pun">.</span><span class="pln">getPlugin</span><span class="pun">(</span><span class="typ">MyPlugin</span><span class="pun">.</span><span class="kwd">class</span><span class="pun">);</span> <span class="pln">     
pm</span><span class="pun">.</span><span class="pln">getPlugin</span><span class="pun">(</span><span class="typ">MyPlugin</span><span class="pun">.</span><span class="kwd">class</span><span class="pun">,</span> <span class="pln"></span> <span class="kwd">new</span> <span class="pln"></span> <span class="typ">OptionID</span><span class="pun">(</span><span class="str">"id:3"</span><span class="pun">));</span> <span class="pln">     
pm</span><span class="pun">.</span><span class="pln">getPlugin</span><span class="pun">(</span><span class="typ">MyPlugin</span><span class="pun">.</span><span class="kwd">class</span><span class="pun">,</span> <span class="pln"></span> <span class="kwd">new</span> <span class="pln"></span> <span class="typ">OptionFromAuthor</span><span class="pun">(</span><span class="str">"donald.duck"</span><span class="pun">));</span> <span class="pln">     
pm</span><span class="pun">.</span><span class="pln">getPlugin</span><span class="pun">(</span><span class="typ">MyPlugin</span><span class="pun">.</span><span class="kwd">class</span><span class="pun">,</span> <span class="pln"></span> <span class="kwd">new</span> <span class="pln"></span> <span class="typ">OptionID</span><span class="pun">(</span><span class="str">"id:3"</span><span class="pun">),</span> <span class="pln"></span> <span class="kwd">new</span> <span class="pln"></span> <span class="typ">OptionWrapInBenchmark</span><span class="pun">());</span> <span class="pln">   </span></pre>

Handling these options inside the plugin is equally straightforward, you can use the already provided _OptionsUtils_ class. Here are a number of example use cases:

<pre class="prettyprint"><span class="kwd">public</span> <span class="pln"></span> <span class="pun"><</span><span class="pln">P</span> <span class="kwd">extends</span> <span class="pln"></span> <span class="typ">Plugin</span><span class="pun">></span> <span class="pln">P getPlugin</span><span class="pun">(</span><span class="kwd">final</span> <span class="pln"></span> <span class="typ">Class</span><span class="pun"><</span><span class="pln">P</span><span class="pun">></span> <span class="pln">requestedPlugin</span><span class="pun">,</span><span class="pln">                                         </span> <span class="typ">GetPluginOption</span><span class="pun">...</span> <span class="pln">options</span><span class="pun">)</span> <span class="pln"></span> <span class="pun">{</span><span class="pln">   </span> <span class="com">// Create our options handler</span><span class="pln">   </span> <span class="typ">OptionUtils</span><span class="pun"><</span><span class="typ">GetPluginOption</span><span class="pun">></span> <span class="pln">ou</span> <span class="pun">=</span> <span class="pln"></span> <span class="kwd">new</span> <span class="pln"></span> <span class="typ">OptionUtils</span><span class="pun"><</span><span class="typ">GetPluginOption</span><span class="pun">>(</span><span class="pln">options</span><span class="pun">);</span><span class="pln">      

   </span> <span class="com">// Return the value of Option X and use a default value if it's not there</span> <span class="pln">   </span> <span class="kwd">int</span> <span class="pln">myValue</span> <span class="pun">=</span> <span class="pln"> ou</span><span class="pun">.</span><span class="kwd">get</span><span class="pun">(</span><span class="typ">OptionX</span><span class="pun">.</span><span class="kwd">class</span><span class="pun">,</span> <span class="pln"></span> <span class="kwd">new</span> <span class="pln"></span> <span class="typ">OptionX</span><span class="pun">(</span><span class="lit">667</span><span class="pun">)).</span><span class="pln">getX</span><span class="pun">();</span><span class="pln">   </span> <span class="com">// Check if some option is there</span><span class="pln">   </span> <span class="kwd">if</span><span class="pun">(</span><span class="pln">ou</span><span class="pun">.</span><span class="pln">contains</span><span class="pun">(</span><span class="typ">OptionY</span><span class="pun">.</span><span class="kwd">class</span><span class="pun">))</span> <span class="pln"></span> <span class="pun">{</span><span class="pln">  
        doSomething</span><span class="pun">()</span><span class="pln">   </span> <span class="pun">}</span> <span class="pln"> </span> </pre>

As you can see, creating interfaces this way gives you great flexibility and keeps the interfaces small but yet extensible. The obvious disadvantages of this method are that it takes usually a minute or two to design the interface and create the corresponding options classes, and that it's not recommended for _high-performance_ interfaces which are called very often (like several thousand invocations per second) with multiple arguments. Decide for yourself if the costs outweigh the benefits.

# <a name="Recommended_Layout"></a>Recommended Layout[](#Recommended_Layout)

We usually create a package of the structure org._domain_._applicationname_. Within this folder you would find a single application main class, containing, amongst others, this code:

<pre class="prettyprint"><span class="typ">PluginManager</span> <span class="pln">pm</span> <span class="pun">=</span> <span class="pln"></span> <span class="typ">PluginManagerFactory</span><span class="pun">.</span><span class="pln">createPluginManager</span><span class="pun">();</span><span class="pln">  
pm</span><span class="pun">.</span><span class="pln">addPluginsFrom</span><span class="pun">(</span><span class="kwd">new</span> <span class="pln">URI</span><span class="pun">(</span><span class="str">"classpath://*"</span><span class="pun">));</span></pre>

These lines will create a new plugin manager instance and tell it to load all classes it sees within the classpath. Except applets and some special cases this should work just fine. Of course you might want to add other locations as well (for example a special plugin-directory).

Below the main package we ususally create a subpackage named _plugins_ or _services_. Inside this package go other subpackages, one for each plugin:

*   plugins

*   storage
*   uriservice
*   systemapi

Inside a single plugin directory, you'd now place the _interface_ of the plugin. How you design your interface is totally up to you, be we'd strongly recommend to keep it small. You could place, for example, inside the package org._domain_._applicationname_.plugins.systemapi the following interface file:

<pre class="prettyprint"><span class="kwd">public</span> <span class="pln"></span> <span class="kwd">interface</span> <span class="pln"></span> <span class="typ">SystemAPI</span> <span class="pln"></span> <span class="kwd">extends</span> <span class="pln"></span> <span class="typ">Plugin</span> <span class="pln"></span> <span class="pun">{</span><span class="pln">   </span> <span class="com">/** Tells the system to open the given url using the default application */</span><span class="pln">   </span> <span class="kwd">public</span> <span class="pln"></span> <span class="kwd">void</span> <span class="pln">openURL</span><span class="pun">(</span><span class="pln">URL href</span><span class="pun">);</span><span class="pln">  
</span><span class="pun">}</span></pre>

Enums and other interfaces could go here as well. The only thing remaining would be the interface's implementation.

> This usually goes into an _impl_ subfolder, one for each plugin:

*   systemapi

*   SystemAPI.java
*   impl

*   win32

*   SystemAPIImpl.java

*   linux

*   SystemAPIImpl.java

*   mac

*   SystemAPIImpl.java

In there one SystemAPIImpl.java file might look like that:

<pre class="prettyprint"><span class="lit">@PluginImplementation</span><span class="pln">  
</span><span class="kwd">public</span> <span class="pln"></span> <span class="kwd">class</span> <span class="pln"></span> <span class="typ">SystemAPIImpl</span> <span class="pln"></span> <span class="kwd">implements</span> <span class="pln"></span> <span class="typ">SystemAPI</span> <span class="pln"></span> <span class="pun">{</span><span class="pln">   </span> <span class="lit">@Init</span><span class="pln">   </span> <span class="kwd">public</span> <span class="pln"></span> <span class="kwd">boolean</span> <span class="pln">init</span><span class="pun">()</span> <span class="pln"></span> <span class="pun">{</span><span class="pln">       </span> <span class="kwd">return</span> <span class="pln">getOS</span><span class="pun">().</span><span class="pln">equals</span><span class="pun">(</span><span class="str">"OSX"</span><span class="pun">);</span><span class="pln">   </span> <span class="pun">}</span><span class="pln">   </span> <span class="kwd">public</span> <span class="pln"></span> <span class="kwd">void</span> <span class="pln">openURL</span><span class="pun">(</span><span class="pln">URL href</span><span class="pun">)</span> <span class="pln"></span> <span class="pun">{</span><span class="pln">  
         doSomething</span><span class="pun">(</span><span class="pln">href</span><span class="pun">);</span><span class="pln">   </span> <span class="pun">}</span><span class="pln">  
</span><span class="pun">}</span></pre>

# <a name="Plugin_Design_Practices"></a>Plugin Design Practices[](#Plugin_Design_Practices)

These hints are by no means required. For small projects you should not encounter any problems if you put all plugins into one big classpath. However, if you intend to publish you plugins as single-JAR plugins for general usage, consider these points:

*   A well designed plugin consists of a small and self-disclosing interface. Inside this interface try to use, if possible, rather standard java types than specialized classes or other interfaces. Also, instead of building one large interface, create several small ones.

*   Consider using options (see above) instead of several overloaded methods.

*   If you publish single-JAR-plugins: Every plugin-JAR should be self contained. This means the plugin must be error-free-inspectable by other users who only have the core plugin available. To achieve this, the plugin-jar should contain all interfaces it depends on and all libraries it uses (<tt>*</tt>see the 2nd comment in the comment section below). If you do not follow this rule, this can happen:

> When an _incomplete plugin_ is deployed into a plugin directory it might get loaded at a random point in time. If a class in your plugin depends on an interface or class that is not in the classpath (and not in your plugin, because you forgot to put it in there), its creation will fail due to a ClassNotFoundException. If however, you put all dependent interfaces and classes into its jar, the framework will be able to load it properly and inspect its explicitly defined dependencies (using the requiredPlugins() attribute). It can then be put on hold until all these are loaded as well.

*   If possible, try to deliver two artifacts: your plugin as a whole, self contained with all related libraries, and a very small interface-jar that only contains your interfaces. This interface jar may be included by other plugin vendors using or implementing that interface. It is also safe to add the interface to an application's classpath.