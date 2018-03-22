Redis存储Media source规则
----
Media source规则包括antifraud和postback。

## Redis存储antifraud规则（以Hash的形式存储）
每个Media source对应一组antifraud规则。
当Redis中没有当前Media source的antifraud规则时，采用默认的antifraud规则。

|Key          | Field          |Value          |备注          |
| ----------  | :-------------: |:--------------:|:-----------:|
|cherrypieserver:**default**:antifraud|ClickFlood|3600|默认|
|cherrypieserver:**default**:antifraud|CTD|0|默认|
|cherrypieserver:**default**:antifraud|Discount|0|默认|
|cherrypieserver:**default**:antifraud|HiJacking|30|默认|
|cherrypieserver:**default**:antifraud|Country|US,BR|默认|
|cherrypieserver:**yep_int**:antifraud|ClickFlood|3600||
|cherrypieserver:**yep_int**:antifraud|CTD|0||
|cherrypieserver:**yep_int**:antifraud|Discount|0||
|cherrypieserver:**yep_int**:antifraud|HiJacking|30||
|cherrypieserver:**yep_int**:antifraud|Country|US,BR,KR||
|cherrypieserver:**fb_funpage**:antifraud|ClickFlood|3600||
|cherrypieserver:**fb_funpage**:antifraud|CTD|0||
|cherrypieserver:**fb_funpage**:antifraud|Discount|0||
|cherrypieserver:**fb_funpage**:antifraud|HiJacking|30||
|cherrypieserver:**fb_funpage**:antifraud|Country|US,BR||
|......|

## Redis存储postback规则（以Hash的形式存储）
每个Media source对应一组postback规则。
当Redis中没有当前Media source的postback规则时，采用默认的postback规则。

|Key          | Field |Value|备注|
| ----------  |:---------:|:-----:|:------------:|
|cherrypieserver:**default**:postback|ios|http://pb.clinkad.com/postback?token=gi8nmvd159mxmde3&status=1&sid={click_id}|默认|
|cherrypieserver:**default**:postback|android|http://pb.clinkad.com/postback?token=gi8nmvd160mxmde3&status=1&sid={click_id}|默认|
|cherrypieserver:**yep_int**:postback|ios|http://pb.clinkad.com/postback?token=gi8nmvd161mxmde3&status=1&sid={click_id}|
|cherrypieserver:**yep_int**:postback|android|http://pb.clinkad.com/postback?token=gi8nmvd162mxmde3&status=1&sid={click_id}|
|cherrypieserver:**fb_funpage**:postback|ios|http://pb.clinkad.com/postback?token=gi8nmvd163mxmde3&status=1&sid={click_id}|
|cherrypieserver:**fb_funpage**:postback|android|http://pb.clinkad.com/postback?token=gi8nmvd164mxmde3&status=1&sid={click_id}|
|......|



