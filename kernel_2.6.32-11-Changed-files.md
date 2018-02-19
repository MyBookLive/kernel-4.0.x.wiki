```
ls -lRt >modified.txt
cat modified.txt | grep -v "Apr 20  2010" > filtered.txt 
cat filtered.txt | grep -v "drwxr-xr-x " > filtered.txt
```
```
.:
total 460
-rw-rw-r--  1 user user      0 Feb 19 07:20 modified.txt
-rw-rw-r--  1 user user   1336 Oct 29  2014 WD-README.txt
-rwxr-xr-x  1 user user   2015 Nov  1  2010 build.sh

./drivers/ata:
total 2272
-rwxr-xr-x 1 user user  92342 Oct  7  2011 sata_dwc_pmp.c
-rw-r--r-- 1 user user  20637 Jul  6  2010 Kconfig
-rw-r--r-- 1 user user   3767 Jul  6  2010 Makefile
-rw-r--r-- 1 user user  87807 Jul  6  2010 sata_dwc_ncq.c

./drivers/md:
total 1240
-rw-r--r-- 1 user user  15740 Oct 13  2010 raid0.c
-rw-r--r-- 1 user user 173184 Oct 13  2010 raid5.c

./drivers/scsi:
total 7772
-rw-r--r-- 1 user user  27182 Sep 29  2011 scsi_sysfs.c

./drivers/usb/core:
total 592
-rw-r--r-- 1 user user  59066 Oct 25  2011 message.c
-rw-r--r-- 1 user user  32774 Sep 15  2011 usb.c

./drivers/usb/gadget:
total 2152
-rw-r--r-- 1 user user   7417 Jul 12  2010 gadget_chips.h
-rw-r--r-- 1 user user  25570 Jul 12  2010 u_ether.c

./drivers/usb/gadget/dwc_otg:
total 1092
-rw-r--r-- 1 user user  90030 Nov 17  2011 dwc_otg_hcd.c
-rw-r--r-- 1 user user  59664 Nov 17  2011 dwc_otg_hcd_intr.c
-rw-r--r-- 1 user user 109942 Sep 29  2011 dwc_otg_cil.c
-rw-r--r-- 1 user user 109893 Sep 29  2011 dwc_otg_cil.c.org
-rw-r--r-- 1 user user  48858 Sep 29  2011 dwc_otg_driver.c
-rw-r--r-- 1 user user  89222 Sep 29  2011 dwc_otg_hcd.c.org
-rw-r--r-- 1 user user  22239 Sep 29  2011 dwc_otg_hcd.h
-rw-r--r-- 1 user user  22032 Sep 29  2011 dwc_otg_hcd.h.org
-rw-r--r-- 1 user user  59433 Sep 29  2011 dwc_otg_hcd_intr.c.org
-rw-r--r-- 1 user user  22500 Sep 29  2011 dwc_otg_hcd_queue.c
-rw-r--r-- 1 user user  21307 Sep 29  2011 dwc_otg_hcd_queue.c.org
-rw-r--r-- 1 user user  40828 Sep 29  2011 dwc_otg_pcd.c
-rw-r--r-- 1 user user  40463 Sep 29  2011 dwc_otg_pcd.c.org
-rw-r--r-- 1 user user  21157 Sep 29  2011 ppc4xx_dma.h
-rw-r--r-- 1 user user  21151 Sep 29  2011 ppc4xx_dma.h.org

./drivers/usb/gadget/dwc_otg/linux:
total 24
-rw-r--r-- 1 user user 8354 Sep 29  2011 dwc_otg_plat.h
-rw-r--r-- 1 user user 8318 Sep 29  2011 dwc_otg_plat.h.org

./drivers/usb/gadget/dwc_otg/sdiff:
total 356
-rw-r--r-- 1 user user 166173 Sep 29  2011 dwc_otg_hcd.c.sdiff
-rw-r--r-- 1 user user  40948 Sep 29  2011 dwc_otg_hcd.h.sdiff
-rw-r--r-- 1 user user 107545 Sep 29  2011 dwc_otg_hcd_intr.c.sdiff
-rw-r--r-- 1 user user  42679 Sep 29  2011 dwc_otg_hcd_queue.c.sdiff

./drivers/leds:
total 272
-rw-r--r-- 1 user user  9056 Apr 24  2012 leds-apollo3g.c
-rw-r--r-- 1 user user 15625 Oct 25  2011 led-class-3g.c
-rw-r--r-- 1 user user  5838 Jun  7  2010 led-class.c
-rw-r--r-- 1 user user  8163 Jun  7  2010 leds-gpio.c
-rw-r--r-- 1 user user  2010 Jun  7  2010 leds.h
-rw-r--r-- 1 user user  1788 Jun  7  2010 Makefile

./drivers/net/ibm_newemac:
total 272
-rw-r--r-- 1 user user 111632 Aug 16  2011 core.c
-rw-r--r-- 1 user user  10607 Aug 16  2011 emac.h
-rw-r--r-- 1 user user   6183 Aug 16  2011 tah.c
-rw-r--r-- 1 user user   3104 Aug 16  2011 tah.h
-rw-r--r-- 1 user user  20547 Oct 13  2010 phy.c
-rw-r--r-- 1 user user  11929 Jul  6  2010 core.h
-rw-r--r-- 1 user user   2973 Jul  6  2010 Kconfig
-rw-r--r-- 1 user user  33503 Jul  6  2010 mal.c

./drivers/char/hw_random:
total 136
-rw-r--r-- 1 user user  7256 Oct 13  2010 trng4xx.c

./drivers/crypto/amcc:
total 304
-rw-r--r-- 1 user user 111274 Oct 13  2010 crypto4xx_alg.c
-rw-r--r-- 1 user user 130307 Oct 13  2010 crypto4xx_core.c
-rw-r--r-- 1 user user  21683 Oct 13  2010 crypto4xx_core.h

./drivers/dma:
total 724
-rw-r--r-- 1 user user  72005 Jul 30  2010 apm82181-adma.c
-rwxr-xr-x 1 user user  28204 Jul 30  2010 ppc460ex_4chan_dma.c
-rwxr-xr-x 1 user user  28381 Jul 30  2010 ppc460ex_4chan_sgdma.c
-rw-r--r-- 1 user user 146110 Jul  6  2010 ppc460ex-adma.c

./drivers/input:
total 232
-rw-r--r-- 1 user user 26451 Jul  6  2010 mousedev.c

./drivers/input/misc:
total 408
-rw-r--r-- 1 user user 17373 Jul  6  2010 a3g_button.c
-rw-r--r-- 1 user user  1363 Jun 10  2010 Makefile

./drivers/mtd/maps:
total 484
-rw-r--r-- 1 user user  9876 Oct 13  2010 physmap_of.c

./drivers/mtd/nand:
total 820
-rw-r--r-- 1 user user  7709 Oct 13  2010 ndfc.c

./arch/powerpc:
total 100
-rw-r--r--  1 user user 24640 Jan 12  2012 Kconfig

./arch/powerpc/boot/dts:
total 1300
-rwxr-xr-x 1 user user 14668 Sep  9  2011 apollo3g.dts
-rwxr-xr-x 1 user user 18206 Oct 13  2010 beech.dts
-rwxr-xr-x 1 user user 17423 Jul 30  2010 bluestone.dts
-rw-r--r-- 1 user user 10955 Jul  6  2010 kilauea.dts

./arch/powerpc/configs/44x:
total 848
-rw-r--r-- 1 user user 49463 Sep 15  2011 apollo_3G_nas_defconfig
-rw-r--r-- 1 user user 42131 Jul  6  2010 acer_defconfig
-rw-r--r-- 1 user user 41846 Jul  6  2010 acer_nas_defconfig
-rw-r--r-- 1 user user 45335 Jul  6  2010 beech_nas_optimized_defconfig
-rw-r--r-- 1 user user 45264 Jul  6  2010 beech_nas_wd_emi_defconfig
-rwxr-xr-x 1 user user 45380 Jul  6  2010 bluestone_defconfig
-rw-r--r-- 1 user user 42256 Jul  6  2010 canyonlands_nas_defconfig
-rw-r--r-- 1 user user 30643 Jul  6  2010 eiger_defconfig
-rwxr-xr-x 1 user user 44358 May 27  2010 beech_defconfig
-rw-r--r-- 1 user user 42565 May 27  2010 canyonlands_defconfig

./arch/powerpc/include/asm:
total 1968
-rw-r--r-- 1 user user 10509 Oct 13  2010 apm82181-adma.h

./arch/powerpc/kernel:
total 1944
-rw-r--r-- 1 user user  4539 Oct 13  2010 dma.c

./arch/powerpc/platforms/44x:
total 68
-rw-r--r-- 1 user user 2862 Aug 26  2011 apollo3g-usb.c
-rw-r--r-- 1 user user  436 Aug 26  2011 Makefile
-rw-r--r-- 1 user user 7466 Oct 13  2010 Kconfig
-rw-r--r-- 1 user user 2468 Oct 13  2010 ppc44x_simple.c
-rwxr-xr-x 1 user user 2864 Jul  6  2010 bluestone-usb.c
-rw-r--r-- 1 user user 1618 Apr 21  2010 apollo3g-gpio.c

./arch/powerpc/sysdev:
total 652
-rw-r--r-- 1 user user 57712 Oct 13  2010 ppc4xx_pci.c
-rw-r--r-- 1 user user  2155 Jul 30  2010 Makefile
-rw-r--r-- 1 user user 15333 Jul 30  2010 ppc4xx_cpm.c

./fs:
total 1892
-rw-r--r-- 1 user user 81857 Apr 15  2011 splice.c
-rw-r--r-- 1 user user 25999 Aug  6  2010 pipe.c

./fs/ext4:
total 996
-rw-r--r-- 1 user user 128245 Jul  6  2010 mballoc.c

./images:
total 3400
-rwxr-xr-x 1 user user    8373 Sep  9  2011 apollo3g.dtb
-rwxr-xr-x 1 user user 3466961 Sep  9  2011 uImage

./security:
total 172
-rw-r--r-- 1 user user  7012 Apr 22  2010 Kconfig
-rw-r--r-- 1 user user   998 Apr 22  2010 Makefile

./security/trustees:
total 52
-rwxr-xr-x 1 user user 11752 May 17  2012 security.c
-rwxr-xr-x 1 user user  7002 Apr 22  2010 fs.c
-rwxr-xr-x 1 user user 19013 Apr 22  2010 funcs.c
-rwxr-xr-x 1 user user  1281 Apr 22  2010 init.c
-rwxr-xr-x 1 user user  2612 Apr 22  2010 internal.h
-rwxr-xr-x 1 user user   176 Apr 22  2010 Makefile

./net/core:
total 760
-rw-r--r-- 1 user user  63113 Oct  8  2010 sock.c
-rw-r--r-- 1 user user  81026 Jul 30  2010 skbuff.c

./net/ipv4:
total 1792
-rw-r--r-- 1 user user  80432 Apr 15  2011 tcp.c

./include/linux:
total 8292
-rw-r--r-- 1 user user   4883 Oct 13  2010 leds.h
-rw-r--r-- 1 user user   7028 Jul 30  2010 async_tx.h
-rwxr-xr-x 1 user user   2724 Apr 22  2010 trustees.h

./crypto:
total 1656
-rw-r--r-- 1 user user  20588 Oct 13  2010 tcrypt.c
-rw-r--r-- 1 user user  58781 Oct 13  2010 testmgr.c
-rw-r--r-- 1 user user 365392 Oct 13  2010 testmgr.h

./crypto/async_tx:
total 84
-rw-r--r-- 1 user user  3096 Jul 30  2010 async_memcpy.c
-rw-r--r-- 1 user user 10085 Jul 30  2010 async_xor.c

./kernel:
total 2928
-rw-r--r-- 1 user user   4338 Jan 23  2012 exit_profile.c
-rw-r--r-- 1 user user    147 Jan 12  2012 exit_profile.h
-rw-r--r-- 1 user user    168 Jan 12  2012 Kconfig.exit
-rw-r--r-- 1 user user   4711 Jan 12  2012 ksysfs.c
-rw-r--r-- 1 user user   4863 Jan 12  2012 Makefile
```