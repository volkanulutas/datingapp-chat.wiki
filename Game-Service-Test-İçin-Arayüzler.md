GameSession başlatabilmek için db de en az 5 soru olmalıdır. 

# Soru eklemek için
http://localhost:8083/fastQuestion/saveAll adresine aşağıdaki örnekdeki gibi json gönderilmelidir.
[
    { "questionContent": "Soru-1" },
    { "questionContent": "Soru-2" },
    { "questionContent": "Soru-3" },
    { "questionContent": "Soru-4" },
    { "questionContent": "Soru-5" }
]

# GameSession başlatabilmek için
http://localhost:8083/fastGame/initiateGameSession adresine örnekdeki gibi json gönderilmelidir.
{
        "gameType": "FAST_DATE",
		"firstParticipant": {
			"id":"test_user_id_1",
                        "nickname": "ManOfHonor",
			"featureList": null
                },
                "secondParticipant": {
        	        "id":"test_user_id_2",
                        "nickname": "OtherNickname",
	                "featureList": null
                }
}

# Soruya cevap vermek için
http://localhost:8083/fastGame/saveAnswer adresine örnekdeki gibi json gönderilmelidir.
{
                "gameSessionId": "5e8b48b3d9e2a2097c111621",
		"questionId": "5e8b0678d9e2a221c0927174",
		"participantId": "test_user_id_1",
		"content": "Soru cevaplandı."
}

Not: Cevap vermek için gönderilen json daki id ler (gameSessionId, questionId) db deki id lere göre güncellenmelidir.