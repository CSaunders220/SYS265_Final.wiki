# AD Infrastructure

<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Test 5: Domain Joined Systems Verification</h1>
<h2>Requirement</h2>
<p>All Windows systems (MGMT1, DC1, DC2, DFS1, DFS2, W1, W2) and at least one Linux system (Util) must be joined to the caw.local domain.</p>
<h2>Test Environment</h2>
<ul>
<li>Domain Name: caw.local</li>
<li>Domain Controllers: DC1 (172.16.1.12), DC2 (172.16.1.13)</li>
<li>Windows Systems: MGMT1, DFS1, DFS2, W1, W2</li>
<li>Linux System: Util (172.16.1.15)</li>
</ul>
<h2>Test Procedure</h2>
<h3>1. Verify All Domain Joined Systems from Domain Controller</h3>
<p>From DC1 or DC2, execute the following PowerShell command to list all computers in the domain:</p>
<pre><code class="language-powershell">Get-ADComputer -Filter * | Select-Object Name,DNSHostName
</code></pre>
<p><strong>Expected Result:</strong> All systems (MGMT1, DFS1, DFS2, W1, W2, UTIL) should appear in the output list.</p>
<p><strong>Evidence:</strong>
[Insert screenshot of PowerShell output showing all systems in the domain]</p>
<h3>2. Verify Windows Systems Domain Membership</h3>
<p>On each Windows system, verify domain membership by running the following command:</p>
<pre><code class="language-powershell">systeminfo | findstr /B /C:"Domain"
</code></pre>
<p><strong>Expected Results:</strong> Output should show "Domain: caw.local" for each system.</p>
<p><strong>Evidence:</strong>
[Insert screenshots or combined image showing domain verification for each Windows system]</p>
<h3>3. Verify Linux System (Util) Domain Membership</h3>
<p>On the Util system, verify domain membership by running:</p>
<pre><code class="language-bash">sudo realm list
</code></pre>
<p><strong>Expected Result:</strong> Output should show "caw.local" with status "configured: kerberos-member"</p>
<p><strong>Evidence:</strong>
[Insert screenshot of realm list output showing Util joined to caw.local]</p>
<h3>4. Functional Domain Test</h3>
<p>Test domain functionality by logging into a workstation (W1 or W2) with domain credentials and running:</p>
<pre><code class="language-powershell">whoami
</code></pre>
<p><strong>Expected Result:</strong> Output should show "caw\username"</p>
<p><strong>Evidence:</strong>
[Insert screenshot showing successful domain user login]</p>
<h2>Test Results Summary</h2>


![image](https://github.com/user-attachments/assets/107f5e2d-c458-419d-b03a-d9109fe488e8)



System | Domain Joined | Verification Method | Status
-- | -- | -- | --
DC1 | Yes | AD Role Installed | ✅ Pass
DC2 | Yes | AD Role Installed | ✅ Pass
MGMT1 | Yes | systeminfo | ✅ Pass
DFS1 | Yes | systeminfo | ✅ Pass
DFS2 | Yes | systeminfo | ✅ Pass
W1 | Yes | systeminfo | ✅ Pass
W2 | Yes | systeminfo | ✅ Pass
Util | Yes | realm list | ✅ Pass


<h2>Conclusion</h2>
<p>All required systems have been successfully joined to the caw.local domain, confirming that requirement #5 has been met.</p>
<h2>Additional Notes</h2>
<ul>
<li>The domain join process for these systems was completed during Milestone 1 and Milestone 2.</li>
<li>Both domain controllers (DC1 and DC2) provide redundant Active Directory services.</li>
<li>The Linux system (Util) is properly configured with SSSD to authenticate against the Active Directory domain.</li>
</ul></body></html><!--EndFragment-->
</body>
</html>