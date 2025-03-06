Th <code>mkvhost.sh</code> file is the bash script that contains the logic to generate the vhost files. It has to be run from the main directory (i.e. <code>./mkvhost.sh &lt;args&gt;</code>), being the &lt;args&gt; directory names relative to the main directory.

What it does:
* Being &lt;dir&gt; each one of &lt;args&gt;, include any <code>*.inc</code> files inside &lt;dir&gt;
* According to the template definitions, copy extra config files in the <code>_conf/</code> directory to <code>/etc/nginx/conf</code> *if they don't exist*. If the necessary file already exists in the target directory, no copy will take place.
* Similarly, files in <code>_snippets/</code> directory will be copied when necessary to <code>/etc/nginx/snippets directory</code>.
* Create/Overwrite the vhost file in <code>../sites-available/${SERVER}</code> (with the SERVER variable defined in your vhost). There will be a server block for http, and below, a separate server block for https in the same file, according to the definitions in the vhost <code>.inc</code> file. If necessary, make sure to backup an existing file with your previous definition.
* Remove and recreate the symlink <code>../sites-enabled/${SERVER}</code>
* Create the specific directory for logs if it doesn't exist
