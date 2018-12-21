<?php

define('API_KEY','744975445:AAGg6oMWCQFH4oAi3d5-3Tvo5v_UU80Slr4');

$admin = "385476843"; // admin idsi

function del($nomi){

array_map('unlink', glob("$nomi"));

}

function put($fayl,$nima){

file_put_contents("$fayl","$nima");

}

function get($fayl){

$get = file_get_contents("$fayl");

return $get;

}

function ty($ch){ 

return bot('sendChatAction', [

'chat_id' => $ch,

'action' => 'typing',

]);

}

function editMessageText(

        $chatId,

        $messageId,

        $text,

        $parseMode = null,

        $disablePreview = false,

        $replyMarkup = nullg,

        $inlineMessageId = null

    ) {

       return bot('editMessageText', [

            'chat_id' => $chatId,

            'message_id' => $messageId,

            'text' => $text,

            'inline_message_id' => $inlineMessageId,

            'parse_mode' => $parseMode,

            'disable_web_page_preview' => $disablePreview,

            'reply_markup' => $replyMarkup,

        ]);

    }

function ACL($callbackQueryId, $text = null, $showAlert = false)

{

     return bot('answerCallbackQuery', [

        'callback_query_id' => $callbackQueryId,

        'text' => $text,

        'show_alert'=>$showAlert,

    ]);

}

function bot($method,$datas=[]){

    $url = "https://api.telegram.org/bot".API_KEY."/".$method;

    $ch = curl_init();

    curl_setopt($ch,CURLOPT_URL,$url);

    curl_setopt($ch,CURLOPT_RETURNTRANSFER,true);

    curl_setopt($ch,CURLOPT_POSTFIELDS,$datas);

    $res = curl_exec($ch);

    if(curl_error($ch)){

        var_dump(curl_error($ch));

    }else{

        return json_decode($res);

    }

}

$update = json_decode(get('php://input'));

$message = $update->message;

$cid = $message->chat->id;

$uid = $message->from->id;

$cty = $message->chat->type;

$mid = $message->message_id;

$name = $message->chat->first_name;

$user = $message->from->username;

$tx = $message->text;

$step = get("poster/$cid.stp");

$sreply = $message->reply_to_message->text;

$ent = $message->entities[0]->type;

mkdir("megadoston");


if($tx == "/start" or $tx == "/start@megauzbbot"){

if($cty == "supergroup" or $cty == "group"){

$file = fopen("id.txt", "a");

$text = "\n$id";

$gettext = fwrite($file, $text);

ty($cid);

bot('sendMessage',[

'chat_id'=>$cid,

'text'=>"🔰Mega adminlari uchun

/start_mega - 🔰 Mega uchun qabulni boshlash

/limit - 🔰Meganda qatnashuvchi kanallar a'zosi limiti

/set_top - 🔰Megani tepasidagi tekstini o'rnatish

/set_bottom - 🔰Megani pastdagi tekstini o'rnatish

/stop_mega - 🔰Mega uchun qabulni yopish

/mega_1 - 🔰Knopkali mega

/mega_2 - 🔰Oddiy mega

/del_mega - 🔰Megani kanallardan o'chirish

/ban - 🔰Ban qilish

/unban - 🔰Bandan chiqarish

/info - 🔰Mega qoidasi

      ♄1�71ￄ1�77 @UzWebStart♄1�71ￄ1�77",

'reply_to_message_id'=>$mid,

]);

}else{

bot('sendMessage',[

'chat_id'=>$cid,

'text'=>"🔶 *Bu Mega* [🔰YOSH MEGA🔰](https://t.me/Yoshmega1) *Kanali Tomonidan Yaratilgan Yagona Mega Assotsatsiyasi*",

'parse_mode'=>'markdown',

'reply_to_message_id'=>$mid,

'reply_markup'=>json_encode(

['inline_keyboard' => [

[['url' => 'https://t.me/megauzbbot', 'text' =>'🔰YOSH MEGA BOT🔰'],],

[['url' => 'https://t.me/YoshMega1', 'text' =>'‍⚒YOSH MEGA⚄1�71ￄ1�77'],],

[['url' => 'https://t.me/UzProKoder', 'text' =>'<Koderlari>?'],],

[['url' => 'https://t.me/aligarx4349', 'text' =>'👨‍💻YaRatuVchi👨‍💄1�71ￄ1�77'],],

[['text'=>'Statistika📊', 'callback_data' => "stat"],], 



]

]),

]);

}

}


if($tx == "/limit@megauzbbot"){

$gett = bot('getChatMember', [

'chat_id' => $cid,

'user_id' => $uid,

]);

$get = $gett->result->status;

if($get =="administrator" or $get == "creator"){

$text = $message->reply_to_message->text;

if(isset($text)){

$ex = explode("\n",$text);

put("megadoston/$cid.limit", "$ex[0]|$ex[1]");

bot('sendmessage',[

'chat_id'=>$cid,

'text'=>"📣Kanal qabul qilishga limit qo'yildi.

📥Eng past a'zolar soni: <b>$ex[0]</b>


📤Eng yuqori a'zolar soni: <b>$ex[1]</b>",

'parse_mode'=>"html",

'disable_web_page_preview' => true,

]);

}else{

bot('sendPhoto',[

'chat_id'=>$cid,

'photo'=>new CURLFile("limit.png"),

'caption'=>"📶Megada qabul limitini sozlash uchun qo'llanma",

]);

}

}

}


if($tx == "/set_top@megauzbbot"){

$gett = bot('getChatMember', [

'chat_id' => $cid,

'user_id' => $uid,

]);

$get = $gett->result->status;

if($get =="administrator" or $get == "creator"){

$text = $message->reply_to_message->text;

if(isset($text)){

put("megadoston/$cid.head", "$text");

bot('sendmessage',[

'chat_id'=>$cid,

'text'=>"🔰Megani 🔼yuqori qismi kiritildi


$text",

'parse_mode'=>"markdown",

'disable_web_page_preview' => true,

]);

}else{

bot('sendPhoto',[

'chat_id'=>$cid,

'photo'=>new CURLFile("mega.png"),

'caption'=>"🔼Mega yuqori qismini sozlash uchun qo'llanma",

]);

}

}

}



if($tx == "/set_bottom@megauzbbot"){

$gett = bot('getChatMember', [

'chat_id' => $cid,

'user_id' => $uid,

]);

$get = $gett->result->status;

if($get =="administrator" or $get == "creator"){

$text = $message->reply_to_message->text;

if(isset($text)){

put("megadoston/$cid.end", "$text");

bot('sendmessage',[

'chat_id'=>$cid,

'text'=>"🔰Megani 🔽pastki qismi kiritildi


$text",

'parse_mode'=>"markdown",

'disable_web_page_preview' => true,

]);

}else{

bot('sendPhoto',[

'chat_id'=>$cid,

'photo'=>new CURLFile("megap.png"),

'caption'=>"🔽Mega pastki qismini sozlash uchun qo'llanma",

]);

}

}

}


// start mega

if($tx == "/start_mega@megauzbbot"){

if($cty == "supergroup" or $cty == "group"){

$gett = bot('getChatMember', [

'chat_id' => $cid,

'user_id' => $uid,

]);

$get = $gett->result->status;

if($get =="administrator" or $get == "creator"){

$ga = file_get_contents("megadoston/$cid.start");

if($ga){

}else{

ty($cid);

put("megadoston/$cid.start", "start");

$ms = bot('sendmessage',[

'chat_id'=>$cid,

'text'=>"🔰*YOSH MEGA BOT Kanal Tashlash Boshlandi!!*


*Ariza tashlash na'munasi:*


` 🔰YOSH MEGA BOT`

`@megauzbbot`

'https://t.me/joinchat/Fvno61eDGRJCUNr5RKuVRw'

`Telegram tarmog'idagi foydali Yosh Mega`


*Izoh:*

*1.* _Chap tomonda 1ta smayl!_

*2.* _Kanal uchun nom 3ta so'zdan oshmagan holatda, bosh harf katta qolgani kichik!_

*3.* _Kanal useri!_

*4.* _Kanal linki!_

*5.* _Kanal uchun info yangi qatordan, 5ta so'zdan oshmagan holatda, bosh harf katta qolgani kichik!_",

'parse_mode'=>'markdown',

]);

$nat = $ms->result->message_id;

bot('pinChatMessage', [

'chat_id' => $cid,

'message_id' => $nat,

]);

}

}

}

}	

//info

if($tx == "/info@megauzbbot"){

bot('sendMessage',[

'chat_id'=>$cid,

'text'=>"*Megaga kanalni tashash qoidalari:*


👍Kanaliz nomi

Kanal usernamesi

Kanal linki 

Kanal izohi


*Misol:*


```🔰YOSH MEGA BOT

@megauzbbot

https://t.me/joinchat/Fvno61eDGRJCUNr5RKuVRw

🔰YOSH MEGA🔰 jamosi uchun maxsus mega```",

'parse_mode'=>'markdown'

]);

}

// end


// mega 1

if($tx == "/mega_1@megauzbbot"){

if($cty == "supergroup" or $cty == "group"){

$gett = bot('getChatMember', [

'chat_id' => $cid,

'user_id' => $uid,

]);

$get = $gett->result->status;

if($get =="administrator" or $get == "creator"){

$ssilka = file_get_contents("megadoston/$cid.ssilka");

$ssilka .= "\nhttps://t.me/joinchat/Fvno61eDGRJCUNr5RKuVRw";

$nom = file_get_contents("megadoston/$cid.nom");

$nom .= "\n🔰YOSH MEGA BOT🔰";

$he = file_get_contents("megadoston/$cid.head");

if($ssilka and $nom and $he){

$son = file_get_contents("megadoston/$cid.son");

if($son){

bot('sendmessage',[

'chat_id'=>$cid,

'text'=>"🔰Mega 📤yuborilgan❄1�71ￄ1�77",

]);

}else{

ty($cid);

del("megadoston/$cid.start");

$tt = [];

$ssilka = explode("\n",$ssilka);

$nom = explode("\n",$nom);

foreach($ssilka as $key=>$ss){

array_push($tt,[["url"=>"$ss","text"=>"$nom[$key]"],]);

}

$head = file_get_contents("megadoston/$cid.head");

$url = file_get_contents("megadoston/$cid.url");

$url .= "\n@megauzbbot";

$url = explode("\n",$url);

foreach($url as $meid){

$send = bot('sendMessage',[

'chat_id'=>$meid,

'text'=>"$head",

'parse_mode'=>"markdown",

'disable_web_page_preview' => true,

'reply_markup'=>json_encode(

['inline_keyboard'=>

$tt

]),

]);

$mem = bot('getChatMembersCount',[

'chat_id' => $meid,

]

);

$son = $mem->result;

$sended = $send->ok;

$mes_id = $send->result->message_id;

///

if($sended){

$mm = fopen("megadoston/$cid.son", "a");

fwrite($mm, "$son\n");

fclose($mm);

///

$mmy = fopen("megadoston/$cid.sended", "a");

fwrite($mmy, "$meid\n");

fclose($mmy);

///

$ttex="$mes_id\n";

$mmyfile = fopen("megadoston/$cid.del", "a");

fwrite($mmyfile, $ttex);

fclose($mmyfile);

///

}else{

$itex="$meid\n";

$tmyfile = fopen("megadoston/$cid.no", "a");

fwrite($tmyfile, $itex);

fclose($tmyfile);

}

}

$qatnash = file_get_contents("megadoston/$cid.sended");

$noqat = file_get_contents("megadoston/$cid.no");

$noqat = str_replace("@megauzbbot\n","",$noqat);

bot('sendmessage',[

'chat_id'=>$cid,

'text'=>"<b>📤YUBORILDI</b>

$qatnash


<b>❌YUBORILMADI</b>

$noqat",

'parse_mode'=>"html",

]);

$ms = bot('sendmessage',[

'chat_id'=>$cid,

'text'=>"<b>📑 Mega Tayyor Boldi Kanalga Tashlash Mumkin!</b>


💻Botni 📣kanaliga 👤admin qilib qoshmaganlar, kanaliga megani tashab, <code>@username +</code> qilishlari shart!


🌐Mega 📥tashash uchun kod:

<code>@megauzbbot $cid</code>",

'parse_mode'=>"html",

'reply_markup'=>json_encode(

['inline_keyboard' => [

[["switch_inline_query"=>"$cid", 'text' => "↗️Kanalga yuborish"],],

]

]),

]);

$nat = $ms->result->message_id;

bot('pinChatMessage',[

'chat_id'=>$cid,

'message_id'=>$nat,

]);

}

}

}

}

}

// end


// mega 2

if($tx == "/mega_2@megauzbbot"){

if($cty == "supergroup" or $cty == "group"){

$gett = bot('getChatMember', [

'chat_id' => $cid,

'user_id' => $uid,

]);

$get = $gett->result->status;

if($get =="administrator" or $get == "creator"){

$ssilka = file_get_contents("megadoston/$cid.ssilka");

$ssilka .= "\nhttps://t.me/joinchat/JFJZGE3EvUcnBdXGoPIIUg";

$nom = file_get_contents("megadoston/$cid.nom");

$he = file_get_contents("megadoston/$cid.head");

$nom .= "\n🔰YOSH MEGA BOT🔰";

if($ssilka and $nom and $he){

$son = file_get_contents("megadoston/$cid.son");

if($son){

bot('sendmessage',[

'chat_id'=>$cid,

'text'=>"🔰Mega 📤yuborilgan!",

]);

}else{

ty($cid);

del("megadoston/$cid.start");

$ssilka = explode("\n",$ssilka);

$nom = explode("\n",$nom);

foreach($nom as $key=>$nom){

$itex="[$nom]($ssilka[$key])\n\n";

$tmyfile = fopen("megadoston/$cid.txt", "a");

fwrite($tmyfile, $itex);

fclose($tmyfile);

}


$head = file_get_contents("megadoston/$cid.head");

$cont = file_get_contents("megadoston/$cid.txt");

$end = file_get_contents("megadoston/$cid.end");

$url = file_get_contents("megadoston/$cid.url");

$url .= "\n@megauzbbot";

$url = explode("\n",$url);

foreach($url as $meid){

$send = bot('sendMessage',[

'chat_id'=>$meid,

'text'=>"$head\n\n$cont\n$end",

'parse_mode'=>"markdown",

'disable_web_page_preview'=>true,

]);

$mem = bot('getChatMembersCount',[

'chat_id' => $meid,

]

);

$son = $mem->result;

$sended = $send->ok;

$mes_id = $send->result->message_id;

///

if($sended){

$mm = fopen("megadoston/$cid.son", "a");

fwrite($mm, "$son\n");

fclose($mm);

///

$mmy = fopen("megadoston/$cid.sended", "a");

fwrite($mmy, "$meid\n");

fclose($mmy);

///

$ttex="$mes_id\n";

$mmyfile = fopen("megadoston/$cid.del", "a");

fwrite($mmyfile, $ttex);

fclose($mmyfile);

///

}else{

$itex="$meid\n";

$tmyfile = fopen("megadoston/$cid.no", "a");

fwrite($tmyfile, $itex);

fclose($tmyfile);

}

}

$qatnash = file_get_contents("megadoston/$cid.sended");

$noqat = file_get_contents("megadoston/$cid.no");

$noqat = str_replace("@megauzbbot\n","",$noqat);

bot('sendmessage',[

'chat_id'=>$cid,

'text'=>"<b>📤YUBORILDI</b>

$qatnash


<b>❌YUBORILMADI</b>

$noqat",

'parse_mode'=>"html",

]);

$ms = bot('sendmessage',[

'chat_id'=>$cid,

'text'=>"<b>📑 Mega Tayyor Boldi Kanalarga Tashlash Mumkin!</b>


💻Botni 📣kanaliga 👤admin qilib qoshmaganlar, kanaliga megani tashab, <code>@username +</code> qilishlari shart!


🌐Mega 📥tashash uchun kod:

<code>@megauzbbot $cid</code>",

'parse_mode'=>"html",

'reply_markup'=>json_encode(

['inline_keyboard' => [

[["switch_inline_query"=>$cid."o", 'text' => "🇺🇿Kanal Tashlash🇺🇿"],],

]

]),

]);

$nat = $ms->result->message_id;

bot('pinChatMessage',[

'chat_id'=>$cid,

'message_id'=>$nat,

]);

}

}

}

}

}

// end


if(isset($update->inline_query)){

$userID = $update->inline_query->from->id;

$theQuery = $update->inline_query->query;

$cid = $update->inline_query->query;

if(mb_stripos($cid,"o")!==false){

$cid = str_replace("o","",$cid);

$head = file_get_contents("megadoston/$cid.head");

$cont = file_get_contents("megadoston/$cid.txt");

$end = file_get_contents("megadoston/$cid.end");

bot('answerInlineQuery', [

'inline_query_id'=>$update->inline_query->id,

'cache_time'=>1,

'results'=>json_encode([[

'type'=>'article',

'id'=>base64_encode(1),

'title'=>"$head",

'input_message_content'=>[

'disable_web_page_preview'=>true,

'parse_mode' => 'markdown',

'message_text'=>"$head\n\n$cont\n$end"],

]])

]);

}else{

$tt = [];

$ssilka = file_get_contents("megadoston/$cid.ssilka");

$nom = file_get_contents("megadoston/$cid.nom");

$ssilka .= "\nhttps://t.me/joinchat/JFJZGE3EvUcnBdXGoPIIUg";

$nom .= "\n🔰YOSH MEGA BOT🔰";

$he = file_get_contents("megadoston/$cid.head");

$ssilka = explode("\n",$ssilka);

$nom = explode("\n",$nom);

foreach($ssilka as $key=>$ss){

array_push($tt,[["url"=>"$ss","text"=>"$nom[$key]"],]);

}

bot('answerInlineQuery', [

'inline_query_id'=>$update->inline_query->id,

'cache_time'=>1,

'results'=>json_encode([[

'type'=>'article',

'id'=>base64_encode(1),

'title'=>"$he",

'input_message_content'=>[

'disable_web_page_preview'=>true,

'parse_mode' => 'markdown',

'message_text'=>"$he"],

'reply_markup'=>[

'inline_keyboard'=>$tt

],

]])

]);

}

}


if($tx == "/ban@megauzbbot"){

if($cty == "supergroup" or $cty == "group"){

$gett = bot('getChatMember', [

'chat_id' => $cid,

'user_id' => $uid,

]);

$get = $gett->result->status;

if($get == "administrator" or $get == "creator"){

$text = $message->reply_to_message->text;

if(isset($text)){

$ex = explode("\n",$text);

$url = file_get_contents("megadoston/$cid.url");

$url = explode("\n",$url);

$key=array_search($ex[1],$url);

if($key!==true){

$nom=file("megadoston/$cid.nom");

array_splice($nom, $key, 1);

$n=fopen("megadoston/$cid.nom","w");


$ssilka=file("megadoston/$cid.ssilka");

array_splice($ssilka, $key, 1);

$s=fopen("megadoston/$cid.ssilka","w");


$url=file("megadoston/$cid.url");

array_splice($ssilka, $key, 1);

$u=fopen("megadoston/$cid.url","w");


for($i=0;$i<count($nom);$i++)

{

  fwrite($n,$nom[$i]);

  fwrite($u,$url[$i]);

  fwrite($s,$ssilka[$i]);

  

}

fclose($n);

fclose($u);

fclose($s);

bot('sendmessage',[

'chat_id'=>$cid,

'text'=>"$ex[1] kanali <b>megadan chiqarildi</b>",

'parse_mode'=>"html",

]);

}

}else{

bot('sendPhoto',[

'chat_id'=>$cid,

'photo'=>new CURLFile("megap.png"),

'caption'=>"🔽Mega pastki qismini sozlash uchun qo'llanma",

]);

}

}

}

}

if($tx == "/unban@megauzbbot"){

if($cty == "supergroup" or $cty == "group"){

bot('unbanChatMember',[

'chat_id'=>$cid,

'user_id'=>$uid

]);

}

bot('sendMessage',[

'chat_id'=>$cid,

'text'=>"📇 @$user bandan chiqarildi Kanalingizni Tashlashingiz Mumkin!!!",

]);

}

if($tx == "/stop_mega@megauzbbot"){

bot('sendMessage',[

'chat_id'=>$cid,

'text'=>"🔰 *Megaga qabul tugadi!*


Birozdan so'ng mega tayyor boladi!


_Iltimos, sabr bilan kuting!_",

'parse_mode'=>'markdown'

]);

}

if($tx == "/stat" or $tx=="/stat@megauzbbot"){

$file = "id.txt"; 

$lines = count(file($file));

     bot('sendMessage',[

     'chat_id'=>$cid,

     'text'=>"📈Bot foydalanuvchilari:\n👤 $lines odamlar\n\n".date("Y-m-d H:i:s", strtotime('5 hour'))."\n\n ",

     'parse_mode'=>'markdown',

     ]);

}

// delete mega

if($tx == "/del_mega@megauzbbot"){

if($cty == "supergroup" or $cty == "group"){

$gett = bot('getChatMember', [

'chat_id' => $cid,

'user_id' => $uid,

]);

$get = $gett->result->status;

if($get == "administrator" or $get == "creator"){

$dd = file_get_contents("megadoston/$cid.del");

ty($cid);


$del= file_get_contents("megadoston/$cid.sended");

$del = explode("\n",$del);

$dd = explode("\n",$dd);

$son = file_get_contents("megadoston/$cid.son");

$son = explode("\n",$son);

foreach($del as $key=>$chan){

$mem = bot('getChatMembersCount',[

'chat_id' => $chan,

]);

$soni = $mem->result;

$nati = $soni - $son[$key];

$mmy = fopen("megadoston/$cid.nat", "a");

fwrite($mmy, "$chan [$nati]\n");

fclose($mmy);

bot('deleteMessage', [

'chat_id'=>$chan,

'message_id'=>$dd[$key],

]);

}

$na = file_get_contents("megadoston/$cid.nat");


$na=substr($na,0,-5);

$ms = bot('sendmessage',[

'chat_id'=>$cid,

'text'=>"<b>📊MEGA BOT Jamosi Kanallar natijasi:</b>


$na",

'parse_mode'=>"html",

]);

$nat = $ms->result->message_id;

bot('pinChatMessage',[

'chat_id'=>$cid,

'message_id'=>$nat,

]);

//del("megadoston/$cid.head");

}

del("megadoston/$cid.nat");

del("megadoston/$cid.sended");

del("megadoston/$cid.no");

del("megadoston/$cid.del");

del("megadoston/$cid.txt");

del("megadoston/$cid.son");

del("megadoston/$cid.ssilka");

del("megadoston/$cid.nom");

del("megadoston/$cid.url");

}

}

// end


// qabul

$tx = explode("\n",$tx);

if((stripos($tx[1],"@")!==false) and (stripos($tx[2],"https://")!==false)){

$start = file_get_contents("megadoston/$cid.start");

if($start){

$tek = file_get_contents("megadoston/$cid.ssilka");

if(stripos($tek,$tx[2])!==false){

}else{

$adm = bot('getChatAdministrators',[

'chat_id'=>$tx[1],

]);

$adok = $adm->ok;

if($adok){

$gett = bot('getChatMember', [

'chat_id' => $tx[1],

'user_id' => $uid,

]);

$get = $gett->result->status;

if($get == "administrator" or $get == "creator"){

$limit = file_get_contents("megadoston/$cid.limit");

$limit = file_get_contents("megadoston/$cid.limit");

if($limit){

list($kam,$kop)=explode("|",$limit);

$mem = bot('getChatMembersCount',[

'chat_id'=>$tx[1],

]);

$son = $mem->result;

if($son>=$kam and $kop>=$son){

$ge = file_get_contents("megadoston/$cid.ssilka");

if($ge){

file_put_contents("megadoston/$cid.ssilka","$ge\n$tx[2]");

}else{

$ssi = $tx[2];

file_put_contents("megadoston/$cid.ssilka","$ssi");

}

$ga = file_get_contents("megadoston/$cid.nom");

if($ga){

file_put_contents("megadoston/$cid.nom","$ga\n$tx[0]");

}else{

file_put_contents("megadoston/$cid.nom","$tx[0]");

}

$gt = file_get_contents("megadoston/$cid.url");

if($gt){

file_put_contents("megadoston/$cid.url","$gt\n$tx[1]");

}else{

file_put_contents("megadoston/$cid.url","$tx[1]");

}

}else{

bot('sendMessage',[

'chat_id'=>$cid,

'text'=>"☝️Sizni kanaliz limitga to'g'ri kelmadi. Odam soni eng ko'pi <b>$kop</b>, eng kami <b>$kam</b> bo'lishi kerak",

'parse_mode'=>"html",

'reply_to_message_id'=>$mid,

]);

}

}else{

$ms = bot('sendMessage',[

'chat_id'=>$cid,

'text'=>"❗️Adminlar kanallar uchun limit o'rnatib qo'yinglar\n/limit@megauzbbot buyrug'i orqalik limit o'rnatasiz.",

]);

$nat = $ms->result->message_id;

bot('pinChatMessage',[

'chat_id'=>$cid,

'message_id'=>$nat,

]);

}

}else{

bot('sendMessage',[

'chat_id'=>$cid,

'text'=>"☝️Siz kanalda adminlar qatorida yo'qsiz!",

'reply_to_message_id'=>$mid,

]);

}

}else{

bot('sendMessage',[

'chat_id'=>$cid,

'text'=>"☝️@megauzbbot ni kanalizga admin qiling va qaytadan urunib ko'ring!",

'reply_to_message_id'=>$mid,

]);

}

}

}

}

?>
