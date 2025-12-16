<html>
<body>
<!--StartFragment--><h2 data-start="120" data-end="158">Service Installation Command Syntax</h2>
<pre class="overflow-visible! px-0!" data-start="160" data-end="225"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="@w-xl/main:top-9 sticky top-[calc(--spacing(9)+var(--header-height))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-text"><span><span>openoptions.flex.exe [verb] [-option:value] [-switch]
</span></span></code></div></div></pre>
<h3 data-start="227" data-end="240"><code data-start="231" data-end="240">install</code></h3>
<p data-start="241" data-end="262">Installs the service.</p>
<hr data-start="264" data-end="267">
<h2 data-start="269" data-end="295">Installation Parameters</h2>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex w-fit flex-col-reverse">
Parameter | Description
-- | --
-username | The username to run the service
-password | The password for the specified username
-instance | An instance name if registering the service multiple times
-autostart | The service should start automatically (default)
-disabled | The service should be set to disabled
-manual | The service should be started manually
-delayed | The service should start automatically (delayed)
-localsystem | Run the service with the Local System account
-localservice | Run the service with the Local Service account
-networkservice | Run the service with Network Service permissions
-interactive | Prompt the user at installation time for service credentials
-sudo | Prompts for UAC if running on Vista / Windows 7 / Windows Server 2008

</div></div><!--EndFragment-->
</body>
</html>