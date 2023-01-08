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
### Create memory database
* Show the post working
* Create a second handler to show all the campaigns sent
```go
type CampaignRepository struct {
	Campaigns []campaign.Campaign
}

func (c *CampaignRepository) Save(campaign *campaign.Campaign) error {

	c.Campaigns = append(c.Campaigns, *campaign)

	return nil
}

func (c *CampaignRepository) Get() []campaign.Campaign {
	return c.Campaigns
}

```