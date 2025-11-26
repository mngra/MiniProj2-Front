<template>
  <section class="page-section">
    <b-container>
      <HeaderPage title="Patrocinadores" />

      <!-- Portfolio Grid Items -->

      <b-row>
        <b-col cols="2"></b-col>
        <b-col>
          <table class="table table-striped">
            <thead class="thead-dark">
              <tr>
                <th scope="col">
                  NOME
                </th>
                
                <th scope="col">GRUPO FOCO</th>
                <th scope="col" class="d-none d-md-table-cell">
                  DATA INICIO
                </th>
              </tr>
            </thead>
            <tbody>
              <tr
                v-for="sponsor of sponsors"
                @click="isMobile ? goToDetails(sponsor._id) : null"
                :key="sponsor._id"
                class="clickable-row"
              >
                <td class="pt-4">{{ sponsor.name }}</td>
                <td class="pt-4">{{ sponsor.type }}</td>
                <td class="pt-4 ">{{ sponsor.startDate }}</td>
              </tr>
            </tbody>
          </table>
        </b-col>
        <b-col cols="2"></b-col>
      </b-row>
    </b-container>
  </section>
</template>

<script>
import HeaderPage from "@/components/HeaderPage.vue";
import { FETCH_SPONSORS } from "@/store/sponsors/sponsor.constants";

import { mapGetters } from "vuex";

export default {
  name: "listSponsors",
  components: {
    HeaderPage
    //Specialist
  },
  data: function() {
    return {
      sponsors: []
    };
  },
  computed: {
    ...mapGetters("auth", ["getProfile"]),
    ...mapGetters("sponsor", ["getSponsors", "getMessage"]),
    classSorter() {
      return {
        "fas fa-sort-alpha-up": !this.reverse,
        "fas fa-sort-alpha-down": this.reverse
      };
    }
  },
  methods: {
    fetchSponsors() {
      this.$store.dispatch(`sponsor/${FETCH_SPONSORS}`).then(
        () => {
          this.sponsors = this.getSponsors;
        },
        err => {
          this.$alert(`${err.message}`, "Erro", "error");
        }
      );
    }
  },
  created() {
    this.fetchSponsors();
  }
};
</script>
