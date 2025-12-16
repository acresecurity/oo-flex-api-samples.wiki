<html>
<body>
<!--StartFragment--><h2 data-start="120" data-end="158">Service Installation Command Syntax</h2>
<pre class="overflow-visible! px-0!" data-start="160" data-end="225"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="@w-xl/main:top-9 sticky top-[calc(--spacing(9)+var(--header-height))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-text"><span><span>openoptions.flex.exe [verb] [-option:value] [-switch]
</span></span></code></div></div></pre>
<h3 data-start="227" data-end="240"><code data-start="231" data-end="240">install</code></h3>
<p data-start="241" data-end="262">Installs the service.</p>
<hr data-start="264" data-end="267">
<h2 data-start="269" data-end="295">Installation Parameters</h2>
<table>
<tr><td>-- </td><td> --</td></tr>
<tr><td>-username</td><td>The username to run the service</td></tr>
<tr><td>-password </td><td>The password for the specified username</td></tr>
<tr><td>-instance </td><td>Instance name if registering the service multiple times</td></tr>
<tr><td>-autostart </td><td>Service starts automatically (default)</td></tr>
<tr><td>-disabled </td><td>Service is installed but set to Disabled</td></tr>
<tr><td>-manual </td><td>Service is installed with Manual start</td></tr>
<tr><td>-delayed </td><td>Service starts automatically with Delayed Start</td></tr>
<tr><td>-localsystem </td><td>Run service under the Local System account</td></tr>
<tr><td>-localservice </td><td>Run service under the Local Service account</td></tr>
<tr><td>-networkservice </td><td>Run service under the Network Service account</td></tr>
<tr><td>-interactive </td><td>Prompts user for service credentials during installation</td></tr>
<tr><td>-sudo </td><td>Prompts for UAC elevation (Vista / Windows 7 / 2008+)</td></tr>
</table>


</div></div><!--EndFragment-->
</body>
</html>