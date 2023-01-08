### Create Campaign Post
* Analyze error after coding
```go
r := chi.NewRouter()
campaignService := campaign.Service{}
hander := handler.Handler{CampaignService: campaignService}
r.Post("/campaigns", hander.CampaignPost)
http.ListenAndServe(":3000", r)
```
```go
func (h *Handler) CampaignPost(w http.ResponseWriter, r *http.Request) {
	var request contract.NewCampaign
	render.DecodeJSON(r.Body, &request)

	id, err := h.CampaignService.Create(request)

	if err != nil {
		http.Error(w, err.Error(), 400)
	}

	render.Status(r, 202)
	render.JSON(w, r, map[string]string{"id": id})
}
```
