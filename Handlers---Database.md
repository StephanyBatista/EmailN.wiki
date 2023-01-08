### Create Campaign Post

```go
	r := chi.NewRouter()
	campaignService := campaign.Service{}
	hander := handler.Handler{CampaignService: campaignService}
	r.Post("/campaigns", hander.CampaignPost)
	http.ListenAndServe(":3000", r)
```
