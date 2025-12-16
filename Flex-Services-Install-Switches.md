<html>
<body>
<!--StartFragment--><h2 data-start="120" data-end="158">Service Installation Command Syntax</h2>
<pre class="overflow-visible! px-0!" data-start="160" data-end="225"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="@w-xl/main:top-9 sticky top-[calc(--spacing(9)+var(--header-height))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-text"><span><span>openoptions.flex.exe [verb] [-option:value] [-switch]
</span></span></code></div></div></pre>
<h3 data-start="227" data-end="240"><code data-start="231" data-end="240">install</code></h3>
<p data-start="241" data-end="262">Installs the service.</p>
<hr data-start="264" data-end="267">
<h2 data-start="269" data-end="295">Installation Parameters</h2>
<html>
<body>
<!--StartFragment--><html><head></head><body>
Parameter | Description
-- | --
-username | The username to run the service
-password | The password for the specified username
-instance | Instance name if registering the service multiple times
-autostart | Service starts automatically (default)
-disabled | Service is installed but set to Disabled
-manual | Service is installed with Manual start
-delayed | Service starts automatically with Delayed Start
-localsystem | Run service under the Local System account
-localservice | Run service under the Local Service account
-networkservice | Run service under the Network Service account
-interactive | Prompts user for service credentials during installation
-sudo | Prompts for UAC elevation (Vista / Windows 7 / 2008+)

</body></html><!--EndFragment-->
</body>
</html>

</div></div><!--EndFragment-->
</body>
</html>