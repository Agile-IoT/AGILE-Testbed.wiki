## Using an Atmel SAMR21 as a 6LoWPAN border router

Prerequisites:
* [SSH connection to the PIs configured](Connecting-To-the-Agile-Gateways)
* [You have followed the IoT-Lab tutorials](https://www.iot-lab.info/tutorials/)
* [IoT-Lab SSH Cli tools](https://github.com/iot-lab/ssh-cli-tools) installed
  on your computer:
<pre>
    sudo pip install iotlabsshcli
</pre>

1. Connect to agile-pi-2:
<pre>
    ssh agile-pi-2
</pre>
2. From the command line on the AGILE Gateway (agile-pi-2), update, build, flash and start the border router:
<pre>
    cd /opt/parts/RIOT
    git checkout 2017.04-branch
    make  WERROR=0 BOARD=samr21-xpro -C examples/gnrc_border_router flash term
</pre>
3. **From another terminal on your local computer**. Build a RIOT networking firmware ($RIOTBASE is
   where the RIOT source code is located on your computer):
<pre>
   cd $RIOTBASE
   make BOARD=iotlab-a8-m3 -C examples/default
</pre>
The firmware is located in **$RIOTBASE/examples/default/bin/iolab-a8-m3/default.elf**

4. Start an experiment on IoT-LAB with 2 nodes:
<pre>
    experiment-cli submit -n test_agile_iot -d 60 -l saclay,a8,154+155
    experiment-cli wait
</pre>
5. A this point, your experiment is started, but you still have to wait for
   the node to boot:
<pre>
    open-a8-cli wait-for-boot
</pre>
   All working nodes ids are listed in the "0" field. The others might have
   encountered a problem and won't be available for during the experiment.

6. Flash the RIOT `default` firmware on the nodes:
<pre>
   open-a8-cli flash-m3 $RIOTBASE/examples/default/bin/iolab-a8-m3/default.elf
</pre>
7. Your experiment is ready but in case of a problem, you may have to reboot
   one the M3 nodes of IoT-LAB:
<pre>
   open-a8-cli flash-m3
</pre>
8. From the terminal on the border router (running on the SAMR21 board attached to the AGILE Gateway),
   you should see the nodes in the RIOT shell by typing the `routers` command.
   This command will also show you the IPv6 addresses of the nodes you can ping from the same shell with:
<pre>
    > ping6 2001:db8::xxxx:xxxx:xxxx:xxxx
</pre>
