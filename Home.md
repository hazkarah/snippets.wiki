 
       `/*
         * Formularios (cascade, deve ser atribuido a chave composta antes do save
         */
        if (bilheteLoteDTO.getFormularios()  != null) {
        	for (BilheteLoteHasFormularioDTO blf : bilheteLoteDTO.getFormularios()) {
        		blf.setTenantId( TenantContext.getCurrentTenant() );
        		blf.setBilheteLote(bilheteLoteDTO);
        		blf.setBilheteLoteId(bilheteLote.getId());
        		if (blf.getAct() != null && blf.getAct().equalsIgnoreCase("add")) {
        			BilheteLoteMetadataFormulario novoFormVinculo = this.blfMapper.toEntity(blf);
        			novoFormVinculo.setId( new BilheteLoteFormularioId(bilheteLote, this.metadataRepository.getOne(blf.getFormularioId())));
        			novoFormVinculo.setBilheteLote(bilheteLote);
        			novoFormVinculo.setFormulario(this.metadataRepository.getOne(blf.getFormularioId()));
        			novoFormVinculo.setDataVinculo( ZonedDateTime.now() );
        			novoFormVinculo.setUserId( userDTO.getId() );
        			bilheteLote.getFormularios().add( novoFormVinculo );
        		} else if (blf.getAct() != null && blf.getAct().equalsIgnoreCase("upd")) { 
        			final BilheteLoteFormularioId blfId =  new BilheteLoteFormularioId(bilheteLote, this.metadataRepository.getOne(blf.getFormulario().getId()));
        			BilheteLoteMetadataFormulario blfUpdate = this.blfMapper.toEntity(blf);
        			blfUpdate.setId( blfId );
        			this.blfRepository.save(blfUpdate);
        		}	if (blf.getAct() != null && blf.getAct().equals("rm")) {
        			final BilheteLoteFormularioId blfId =  new BilheteLoteFormularioId(bilheteLote, this.metadataRepository.getOne(blf.getFormulario().getId()));
        			bilheteLote.getFormularios().remove( blfId);
        			this.blfRepository.delete( blfId );
        		}
        	}
        }`  
