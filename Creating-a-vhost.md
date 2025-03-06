For creating a vhost, you have to check the existing vhost types and choose the one that fits your needs. So, check the [[Templates]] page if you don't know the existing vhost types and find the proper one.

1. Create a directory for your vhost in the working directory. It can be any name, but the recommended name is the same name as your vhost (not needed FQDN).
1. Place a copy of the example file for your vhost in this directory. Again, this file can have any name, as long as it has the <code>.inc</code> extension. The recommended name here is _vhost_<code>.inc</code>.
1. Edit the _vhost_<code>.inc</code> file and set the parameters for your vhost.
1. Once you've finished editing, you have to generate the vhost files with [[mkvhost]]. From the working directory, run <code>./mkvhost &lt;dir&gt;</code>, where &lt;dir&gt; is the directory name you created for your vhost. You can use several directories as arguments. A message will appear saying that the vhost file, link and log files have been created.
1. Check the <code>/etc/nginx/conf.d</code> directory for the instructions given in every template.
1. Check with <code>nginx -t</code> that there are no errors. Also, if you want, you can take a look at the contents of the generated file.
1. When you please, you can restart nginx.


That's all!!