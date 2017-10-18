[![Build 상태](https://travis-ci.org/blacksphere/blackmagic.svg?branch=master)](https://travis-ci.org/blacksphere/blackmagic)
[![Gitter](https://badges.gitter.im/Join%20Chat.svg)](https://gitter.im/blacksphere/blackmagic?utm_source=badge&utm_medium=badge&utm_campaign=pr-badge)
[![기부](https://img.shields.io/badge/paypal-donate-blue.svg)](https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=N84QYNAM2JJQG)
[![Kickstarter](https://img.shields.io/badge/kickstarter-back%20us-14e16e.svg)](https://www.kickstarter.com/projects/esden/1bitsy-and-black-magic-probe-demystifying-arm-prog)

<p align="center"><img src="https://raw.githubusercontent.com/wiki/blacksphere/blackmagic/images/bmpm2-black-final-top-clean2.jpg" width="100%"></p>

Black Magic Probe는 임베디드 마이크로프로세서를 위한 디버깅 툴입니다. 마이크로프로세서가 실행되는 동안 어플리케이션의 '내부'를 들여다 볼 수 있습니다. 마이크로프로세서가 제공하는 JTAG이나 SWD(Serial Wire Debugging)을 사용해서 대상 마이크로프로세서의 상태를 제어하고 조사할 수 있습니다. probe는 표준 USB 인터페이스를 사용해서 호스트 컴퓨터에 연결합니다. 사용자는 GDB(GNU source level debugging software)를 사용해서 제어가 가능합니다.

## 기능:
* ARM Cortex-M과 Cortex-A 기반 마이크로컨트롤러 대상
* JTAG이나 SWD 인터페이스를 사용해서 타겟 프로세서에 연결
* 완전한 디버깅 기능 제공 : watchpoints, flash memory breakpoints, memory와 register 조사, flash memory 프로그래밍 등
* [[Serial Wire Debug TRACESWO 지원]]와 [[Semihosting / Host IO 지원]]
* 호스트 컴퓨터의 인터페이스는 표준 USB CDC ACM 장치(가상 시리얼 포트)이며 Linux나 OS X에서는 별도의 드라이버를 설치하지 않아도 됨
* GNU debugger와 다른 GNU개발 도구들을 통합하여 동작하도록 GDB 확장 리모트 디버깅 프로토콜 구현
* 펌웨어 업그레이드가 가능하도록 USB DFU class 구현
* Windows, Linux, Mac 환경에서 동작

## The Black Magic Probe로 할 수 있는 것들:
* 어플리케이션을 타겟 flash memory나 RAM에 load
* 프로그램에서 single step 동작
* 실시간으로 프로그램을 실행하고 필요에 따라서 halt 가능
* CPU register와 memory를 조사하고 수정가능
* call stack의 backtrace 가능
* 6개 하드웨어가 제공하는 breakpoint 설정 가능
* 4개 하드웨어가 제공하는 read/write/access watchpoint 설정 가능
* RAM에서 어플리케이션을 실행하는 경우 software breakpoint 수에 제한이 없음

## 지원 타겟:
<p align="center">
<a href="https://raw.githubusercontent.com/wiki/blacksphere/blackmagic/images/bmpm_ARM_Cortex-M_targets.png"><img src="https://raw.githubusercontent.com/wiki/blacksphere/blackmagic/images/bmpm_ARM_Cortex-M_targets.png" width="100%"></a><br/>
<a href="https://raw.githubusercontent.com/wiki/blacksphere/blackmagic/images/bmpm_ARM_Cortex-A_alpha_targets.png"><img src="https://raw.githubusercontent.com/wiki/blacksphere/blackmagic/images/bmpm_ARM_Cortex-A_alpha_targets.png" width="100%"></a>
</p>


## 구매하기:
 * 한국: [subak.io](https://subak.io/?page_id=1415) Black Magic Probe V2.1 (최신)

Black Magic Probe 정품 하드웨어를 구입해 주시면 일부 금액은 소프트웨어가 계속 개발될 수 있도록 지원됩니다. 감사합니다! :)

## Contact:
* 질문이나 제안이 있는 경우 [![Gitter](https://badges.gitter.im/Join%20Chat.svg)](https://gitter.im/blacksphere/blackmagic?utm_source=badge&utm_medium=badge&utm_campaign=pr-badge)에 가입하세요.
* [mailinglist](http://sourceforge.net/p/blackmagicdebug/mailman/)
