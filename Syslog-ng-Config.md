+ Caution:
 - For syslog-ng source -> 'network' with transport protocol (udp) at source need udp destination setting at destination to receive log.

+ On syslog server:

/etc/syslog-ng/conf.d/*

=> bimax.conf is for internal log
=> bimax_ext.conf is for log from external edge

`[7/12/17, 2:00:20 PM] Thang Nguyen: VNPT + FPT phần piwik đang gộp`
`[7/12/17, 2:00:28 PM] Thang Nguyen: mà cái QoS thì lâyus API`
`[7/12/17, 2:00:31 PM] Thang Nguyen: của mỗi VNPT`
`[7/12/17, 2:00:35 PM] Thang Nguyen: như thế là ko nhất quán`
`[7/12/17, 2:00:39 PM] Victor Tran: ko , con số đó cũng là gôm luôn đó`
`[7/12/17, 2:00:45 PM] Victor Tran: vì counters cũng tính từ logs`
`[7/12/17, 2:00:49 PM] Thang Nguyen: ok vậy ổn`
`[7/12/17, 2:00:50 PM] Thang Nguyen: à à`
`[7/12/17, 2:00:55 PM] Victor Tran: logs đang gộp thì số liệu cũng gộp`
`[7/12/17, 2:01:11 PM] Victor Tran: e nhớ là từ syslog-ng ra logs files`
`[7/12/17, 2:01:20 PM] Victor Tran: từ đó rẽ 2 nhánh : bimax và counters`
`[7/12/17, 2:01:26 PM] Thang Nguyen: à đúng rồi`
`[7/12/17, 2:01:38 PM] Thang Nguyen: có 2 cái config syslog`
`[7/12/17, 2:01:42 PM] Thang Nguyen: 1 cái dùng ip local`
`[7/12/17, 2:01:46 PM] Thang Nguyen: 1 cái bimax_ẽt`
`[7/12/17, 2:01:53 PM] Victor Tran: ừ, 2 đầu nhận logs thôi`
`[7/12/17, 2:01:58 PM] Victor Tran: nhưng write xuống cùng 1 file`
`[7/12/17, 2:02:02 PM] Thang Nguyen: ok`
`[7/12/17, 2:02:05 PM] Thang Nguyen: trong VNPT`
`[7/12/17, 2:02:10 PM] Thang Nguyen: cái local là của VNPT`
`[7/12/17, 2:02:18 PM] Thang Nguyen: còn ext là từ edge FPT à a`
`[7/12/17, 2:02:18 PM] Victor Tran: yes`
`[7/12/17, 2:02:25 PM] Thang Nguyen: (y)`
`[7/12/17, 2:02:47 PM] Victor Tran: nếu muốn refuse logs thằng nào thì off đầu listen thôi`