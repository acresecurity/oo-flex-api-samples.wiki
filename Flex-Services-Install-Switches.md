<html>
<body>
<!--StartFragment--><h3 data-start="141" data-end="195">Command Line Parameters for Installing the Service</h3>
<p data-start="197" data-end="208"><strong data-start="197" data-end="208">Syntax:</strong></p>
<pre class="overflow-visible! px-0!" data-start="209" data-end="270"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="@w-xl/main:top-9 sticky top-[calc(--spacing(9)+var(--header-height))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>openoptions</span><span><span class="hljs-selector-class">.flex</span></span><span><span class="hljs-selector-class">.exe</span></span><span> </span><span><span class="hljs-selector-attr">[verb]</span></span><span> </span><span><span class="hljs-selector-attr">[-option:value]</span></span><span> </span><span><span class="hljs-selector-attr">[-switch]</span></span><span>
</span></span></code></div></div></pre>
<p data-start="272" data-end="281"><strong data-start="272" data-end="281">Verb:</strong></p>
<ul data-start="282" data-end="316">
<li data-start="282" data-end="316">
<p data-start="284" data-end="316"><code data-start="284" data-end="293">install</code> — Installs the service</p>
</li>
</ul>
<hr data-start="318" data-end="321">
<h3 data-start="323" data-end="347">Available Parameters</h3>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex w-fit flex-col-reverse">
Parameter | Description
-- | --
* -username | The username to run the service
* -password | The password for the specified username
* -instance | An instance name if registering the service multiple times
* -autostart | The service should start automatically (default)
* -disabled | The service should be set to disabled
* -manual | The service should be started manually
* -delayed | The service should start automatically (delayed)
* -localsystem | Run the service with the Local System account
* -localservice | Run the service with the Local Service account
* -networkservice | Run the service with the Network Service account
* -interactive | Prompts the user at installation for service credentials
* -sudo | Prompts for UAC if running on Vista / Windows 7 / 2008

</div></div><!--EndFragment-->
</body>
</html>