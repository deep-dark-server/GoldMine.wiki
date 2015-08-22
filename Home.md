PoolC Server Jam #1

# 개요

누구나 와서 **서버 프로그래밍**을 재미있게 즐길 수 있는 행사

# 목표

* 상대 서버와 최대한 많은 interaction을 하면서 credit을 획득

* 서버 구조 및 플랫폼의 설계, 구현에 대한 공유

# 용어

**대회 서버**

	문제 출제, 채점, 참가자 서버 현황 및 순위를 종합하는 서버. 주최측에서 준비한다.

**참가자 서버**

	참가자가 주최측에서 요구하는 protocol을 준수하여 구현하는 서버.

**플랫폼**

	서버를 구현하기 위해 사용하는 언어, 환경과 그것을 구동하는 가상 머신의 환경.

**문제**

	대회 서버가 참가자 서버에게 주는 것으로 출제/검증은 쉽지만 풀기는 어려운 모델을 선택한다. 예를 들어 소인수분해.

**credit**

	참가자 서버가 문제를 풀어 얻는 점수. 이 값으로 rank가 매겨지고 rank를 사용하여 전체적으로 획득하는 credit을 조정하여 balance를 맞춘다.

# 내용

## distribute-consume

각 참가자는 다음의 동작을 수행하는 서버를 작성한다.

* 대회 서버에 등록(**register**)

* 대회 서버로부터 문제를 받아(**issue**), 다른 서버에게 전달(**distribute**)

* 다른 서버로부터 문제를 받아(**recv**), 그것을 푼 후, 대회 서버에게 응답(**answer**)

* 혹은 대회 서버로부터 문제를 받아, 스스로 풀고(**consume**) 대회 서버에게 응답

참가자 서버 A, B가 distribute-answer를 수행하면 두 서버 모두 점수를 획득한다. 하지만 A가 consume-answer를 수행하면 혼자 점수를 획득할 수도 있다. 단, consume-answer는 시간당 회수 제한이 있으니 적절한 load-balancing을 어떤 비율로 distribute/consume을 처리할 지 전략이 필요하다.

단, distribute-answer를 장려하기 위해 이를 수행할 경우 consume-answer의 회수 제한을 조금씩 풀어준다.

## interface

참가자 서버는 다음의 명세를 구현해야 한다. *(상세 message 형태는 후술한다)*

* **register** 대회 서버에 user-id, hostname, protocol-type을 등록한다.

* **issue** 대회 서버로부터 문제를 발급받는다.

* **servers** 다른 참가자의 서버 정보를 조회한다.

* **distribute** 대회 서버로부터 다른 참가자 서버 정보를 조회받아 대상 서버에게 문제를 전달한다.

* **recv** 다른 서버로부터 문제를 받아서 처리할 수 있어야 한다.

* **answer** 대회 서버에게 문제 id와 답을 전달한다.

* **ping** 대회 서버가 참가자 서버의 응답 속도를 측정하기 위해 보낸다.

* **pong** 대회 서버로부터 불시에 받은 **ping**에 대해 지정된 시간 내에 alive pong을 보낸다. 그렇지 못할 경우 점수가 대량으로 깍인다.

message는 http(**10080**), binary(**10081**) 2개의 type으로 나뉜다. 참가자는 둘 중 하나를 혹은 둘 다 구현해도 된다. 단, message의 특성 상 binary가 좀 더 compact해서 성능상 이득을 볼 수 있다.

참가자들이 사용하는 message protocol에 따라 consume-answer로 획득하는 credit 양이 조절될 수 있다. 예를 들어, binary protocol을 구현한 사람이 한 명만 있을 경우 http에 비해 consume-answer로 얻을 수 있는 credit 양이 n배 가량 많아야 한다. 물론 여기에 upkeep이 적용된다. *추후 대략적인 balance 계산을 통해 n 값 결정이 필요하다.*

## upkeep system

1등의 압승을 막기 위해 rank가 높을 수록 answer를 통해 얻는 credit의 양을 비율로 감소시킨다. 이는 distribute-answer와 consume-answer 양 쪽에 모두 적용된다. 특히 consume-answer로 얻는 비율이 극적으로 줄어들기 때문에 1등 참가자는 보다 열심히 다른 서버들에게 distribute해야 한다.

## 기타

대회 공유 페이지에서는 각 참가자들의 서버 현황(stat)과 credit rank을 보여준다. *어떻게 보여줄 지에 따라 재미를 유도할 수 있을 것 같다.*

참가자는 각자의 서버 및 설계를 어떻게 구축하였는지, 그 과정에서 어떠한 troubleshooting을 했는지를 공유한다. *그려서 발표하는게 좋을 것 같은데, 그릴 수 있는 공간을 얻으면 좋을 것 같다.*

# message구조

http는 지정된 url 형식에 맞춰 요청한다. 필요 시 body에 json 형태로 값이 전달될 수 있다.

binary는 message type을 앞에 붙이고 아래 명세대로 byte serial이 전달된다. little endian을 사용한다. 편의를 위해 일부 field를 fixed size로 변경할 수 있다.

<table>
  <tr>
    <td>msg</td>
    <td>http</td>
    <td>binary</td>
  </tr>
  <tr>
    <td>register</td>
    <td>/register/user-id/protocol</td>
    <td>[user-id:short][protocol:char]</td>
  </tr>
  <tr>
    <td>issue</td>
    <td>/issue
problem</td>
    <td>[problem:96bit int]</td>
  </tr>
  <tr>
    <td>servers</td>
    <td>/servers
[ { user-id,rank,ip,protocol}, …]</td>
    <td>[count:short]
[user-id:short][rank:short][ip:int][protocol:char]
...</td>
  </tr>
  <tr>
    <td>distribute</td>
    <td>/distribute/problem</td>
    <td>[problem:bigint(16)]</td>
  </tr>
  <tr>
    <td>answer</td>
    <td>/answer/problem/pn1,pn2,pn3</td>
    <td>[problem:bigint(16)][pn1:int][pn2:int][pn3:int]</td>
  </tr>
  <tr>
    <td>ping</td>
    <td>/ping</td>
    <td>none</td>
  </tr>
  <tr>
    <td>pong</td>
    <td>/pong</td>
    <td>none</td>
  </tr>
</table>


problem은 int 형의 pn(*prime number*) 3개의 곱이므로 최대 96bit의 integer이다. 편의상 16bytes bigint로 표기했다. http의 url로 전달 시 해당 숫자의 10진수 printable text로 정의한다.

지원하는 protocol 값은 다음과 같이 표기한다.

<table>
  <tr>
    <td>http</td>
    <td>binary</td>
    <td>both</td>
  </tr>
  <tr>
    <td>1</td>
    <td>2</td>
    <td>3</td>
  </tr>
</table>


# 진행

참가자는 사전 등록을 통해 자신의 id를 등록한다. aws 본인 계정이 없고 결제가 여의치 않을 경우 *r3.large*나 *r3.xlarge*를 주최측에서 발급해준다. [http://aws.amazon.com/ko/ec2/pricing/](http://aws.amazon.com/ko/ec2/pricing/)

참가자는 적절히 팀을 구성한다. 불필요 시 혼자 진행한다. 대회 서버로부터 발급받는 문제를 효율적으로 푸는 코드를 구현하고, 대회 서버 및 다른 서버들과 협력하기 위한 interface를 적절한 protocol을 택해 구현한다.

구현이 완료되면 aws tokyo region에 서버를 구동하고, 모니터링 도구를 설치한 후, 서버를 구동해 지정된 시간까지 라이브 서비스를 진행한다. 전체 서비스 현황을 보고 참가자들은 어떤 참가자와 협력할지, 혹은 어떤 참가자에 과도한 요청을 보내 제거할 지를 결정한다.

지정된 라이브 시간까지 소진되면 credit rank도 보고, 각자 어떻게 서버를 설계/구현했고 플랫폼에 배포/운용했는지 발표한다.

총 진행 시간은 *7시간 정도로 예상*한다. 12시쯤 모여서 6시까지 개발/라이브하고, 7시까지 발표. 그리고 그 후에 밥 먹으러 이동. 참가 인원의 수를 고려해서 샌드위치 류의 점심이나 중간에 과자 및 음료를 제공하면 좋을 것 같다.

밤을 샐 수 있는 공간을 빌릴 수 있다면*(레지던스 등)* 밤새는 시간을 넣는 것도 괜찮을 것 같다. 단 이 때 간식은 제공해줄 수 있지만 식비는 제공하지 않는다.

# 준비

## 대회 서버

boost + crow + redis 정도로 구성한다. failover를 위해 load balancer를 앞에 두거나 proxy 혹은 ms 구조 등을 고민해봐야 한다. 문제는 간단히 32bit 소수 3개의 곱 = 96bit에 대한 소인수 분해면 적당할 것 같다.

## 모니터링 시스템 

참가자의 서버에 설치하여 5초에 한 번씩 cpu, mem, net stat을 수집하여 대회 서버에 전달한다. 대회 서버는 저장된 정보를 토대로 적절히 visualize해준다.

iostat -yc 1 1

free -m

ifstat -n -z -q -i eth0 0.1 1

top -b -n1

## 행사

* aws에 접근하여 작업을 진행할 수 있을 정도의 외부 네트워크가 원활한 장소가 필요

* 장소 대절 비용, 기타 장비/인프라 설치/사용 비용을 고려하여 참가비 계산

* 사전 참가 인원을 파악하여 필요

# 추가

* aws에 돈을 많이 투자하여 좋은 성능의 서버를 사용하게 하는 것 혹은 여러 서버를 load balancing할 수 있게 구축하는 것을 허용할 것인가

# 보안

* 참가자가 다른 참가자의 서버를 공격 시 어떻게 제재

* 참가자가 대회 서버를 공격 시 어떻게 방어할 것인가

