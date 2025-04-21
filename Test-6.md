<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Test 6: AD Security Group with Linux Sudo Access</h1>
<h2>Requirement</h2>
<p>Create an AD security group called "linux-admins". Members of this group should be able to sudo to root on one of your Linux systems.</p>
<h2>Test Environment</h2>
<ul>
<li>Domain: caw.local</li>
<li>Domain Controller: DC1/DC2</li>
<li>Linux System: Util (172.16.1.15)</li>
<li>Test User: Chris.Saunders@caw.local - Galen.Dively@caw.local - CJ.Batista@caw.local </li>
</ul>
<h2>Implementation Procedure</h2>


<ol>
<li>SSH to Util using the AD account in the linux-admins group:</li>
</ol>
<pre><code class="language-bash">ssh linuxadmin@caw.local@util
</code></pre>
<ol start="2">
<li>Verify sudo access:</li>
</ol>
<pre><code class="language-bash"># List sudo privileges
sudo -l

# Test sudo access
sudo whoami
</code></pre>
<p><strong>Expected Results:</strong></p>
<ul>
<li>The <code>sudo -l</code> command should show that the user has sudo privileges</li>
<li>The <code>sudo whoami</code> command should return "root"</li>
</ul>
<p><strong>Evidence:</strong>
[Insert screenshot showing successful sudo access]</p>
<h2>Test Results Summary</h2>

Test Step | Description | Status
-- | -- | --
1 | Create AD security group "linux-admins" | ✅ Pass
2 | Add test user to the group | ✅ Pass
3 | Configure Linux system for AD group sudo access | ✅ Pass
4 | Verify sudo access for group member | ✅ Pass


<h2>Conclusion</h2>
<p>The requirement has been successfully implemented and tested. The "linux-admins" AD security group has been created and properly configured to allow members to use sudo to obtain root access on the Util Linux system.</p>
<h2>Additional Notes</h2>
<ul>
<li>This implementation leverages SSSD's integration with Active Directory</li>
<li>The configuration allows centralized management of Linux admin privileges through Active Directory</li>
<li>For security purposes in a production environment, consider implementing more granular sudo permissions</li>
</ul></body></html><!--EndFragment-->
</body>
</html>